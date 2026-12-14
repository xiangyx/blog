---
date : '2026-12-14'
title : OAuth 2.0 Client Credentials Flow (Microsoft Entra)
slug: oauth2-client-credentials
tags: 
  - Learning
  - Azure
---

# OAuth 2.0 Client Credentials Flow

Notes from reading the Microsoft doc: [OAuth 2.0 client credentials flow on the Microsoft identity platform](https://learn.microsoft.com/en-us/entra/identity-platform/v2-oauth2-client-creds-grant-flow).

## TL;DR

- The **client credentials grant** lets an **app call another API as itself**. No user is involved.
- Typical use: **server-to-server / background jobs / daemons / service accounts**.
- Only **confidential clients** (apps that can keep a secret, e.g. a backend service) can use it. Never ship the credential in a SPA, a mobile app, or source code.
- Permissions are granted **directly to the app** by an admin (**application permissions / app roles**), not delegated from a user.
- The response contains **only an access token**. You get **no refresh token**. When the token expires, request a new one with the same credentials.
- Prefer **MSAL** over hand-crafting the HTTP calls. MSAL handles token caching and assertion signing for you.

## High-level diagram

```text
 ┌──────────────┐                         ┌──────────────────────────┐
 │    Admin     │ (1) Grant app           │  Microsoft Entra ID      │
 │ (one-time)   │────permissions─────────▶│  (login.microsoftonline) │
 └──────────────┘  admin consent / ACL    │                          │
                                          │  /{tenant}/adminconsent  │
                                          │  /{tenant}/oauth2/v2.0/  │
 ┌──────────────┐                         │        token             │
 │  Daemon /    │ (2) POST /token         │                          │
 │  Backend app │   client_id           ─▶│  validates credential +  │
 │ (confidential│   scope=<api>/.default  │  checks granted app      │
 │   client)    │   credential*           │  permissions             │
 │              │   grant_type=           │                          │
 │              │     client_credentials  │                          │
 │              │◀─ (3) access_token ─────│                          │
 │              │    (Bearer, ~1h, no     └──────────────────────────┘
 │              │     refresh token)
 │              │
 │              │ (4) GET /resource       ┌──────────────────────────┐
 │              │  Authorization: Bearer ▶│  Resource / Web API      │
 │              │                         │  (e.g. Microsoft Graph)  │
 │              │◀─ (5) data ─────────────│  validates token, checks │
 └──────────────┘                         │  `roles` claim or ACL    │
                                          └──────────────────────────┘

 * credential = client_secret | certificate-signed JWT | federated JWT
```

Step by step:

1. **Get authorization (one-time).** An admin grants the app permission to the resource. The admin does this through *admin consent* for app roles, or the resource adds the app to its own ACL.
2. **Request a token.** The app `POST`s to `https://login.microsoftonline.com/{tenant}/oauth2/v2.0/token` with its `client_id`, a credential, `scope=<resource App ID URI>/.default` and `grant_type=client_credentials`.
3. **Receive the token.** Entra ID returns `{ token_type: "Bearer", expires_in: 3599, access_token: "..." }`.
4. **Call the API.** The app sends `Authorization: Bearer <access_token>` with each request.
5. **The API authorizes the call.** It validates the token, then checks the `roles` claim or the caller's `appid`/`iss` against its ACL.
6. When the token expires, go back to step 2.

## Authorization options: how the app is allowed to access the API

Before the app can get a useful token, it needs **direct authorization** to the resource. There are two common ways:

| Option                                  | How it works                                                                                                                                                  | When to use                                                                                                                            |
| --------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------- |
| **Access Control List (ACL)**           | The resource keeps its own list of trusted client app IDs. It reads `appid` + `iss` from the token and checks them against the list.                          | Test clients (e.g. E2E tests against your API), daemons that access data of consumer (personal Microsoft account) users.               |
| **Application permissions (app roles)** | The API exposes **app roles** in its app registration. The client app requests them, and a **tenant admin consents**. The token then carries a `roles` claim. | Data owned by an organization, e.g. Microsoft Graph `Mail.Read` (all mailboxes) or `Directory.Read.All`. **Recommended** for org data. |

Gotchas:

- **Delegated permissions don't apply.** There is no user, so the app must use application permissions (app roles).
- **Role-less tokens.** Entra ID will issue app-only tokens **without** a `roles` claim, because the ACL pattern depends on it. Your API must therefore always check permissions. To block role-less tokens entirely, enable **"Assignment required"** on the API's enterprise app.
- **ACL check.** When using an ACL, validate **both** `appid` **and** `iss`. Checking only the app ID is not enough.
- **Admin consent URL.** Send the admin to the admin consent endpoint:
  ```http
  GET /{tenant}/adminconsent?client_id={app-id}&state=12345&redirect_uri=http%3A%2F%2Flocalhost%2Fmyapp%2Fpermissions HTTP/1.1
  Host: login.microsoftonline.com
  ```
  On success, the redirect comes back with `?tenant=...&state=...&admin_consent=True`. On failure, it carries `?error=permission_denied&...`.

## Authentication options: how the app proves who it is

All three options call the same `/token` endpoint with `grant_type=client_credentials` and `scope=<resource>/.default`. Only the **credential part** of the request changes.

|                               | 1. Shared secret                                               | 2. Certificate                                                                                                                                | 3. Federated credential                                                                                                                                   |
| ----------------------------- | -------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **What the app sends**        | `client_secret=<secret>` (or HTTP Basic auth header)           | `client_assertion_type=urn:ietf:params:oauth:client-assertion-type:jwt-bearer` + `client_assertion=<JWT signed with your cert's private key>` | Same two params as the certificate option, but the `client_assertion` is a JWT **issued by another IdP**                                                  |
| **Who creates the assertion** | – (static string)                                              | **Your app** signs it                                                                                                                         | **External IdP** (e.g. Kubernetes, GitHub Actions, another cloud)                                                                                         |
| **Registered on the app**     | Client secret                                                  | Certificate (public key)                                                                                                                      | Federated identity credential (trust: issuer + subject + audience)                                                                                        |
| **Security level**            | Lowest. A long-lived secret that can leak and must be rotated. | Higher. The private key never leaves the app/Key Vault.                                                                                       | Highest. **No secret to store or rotate** at all.                                                                                                         |
| **Best for**                  | Quick start, dev/test                                          | Production workloads that can manage certs                                                                                                    | Workloads running **outside Azure** (or in CI/CD) that already have an identity token from their platform. This is called *workload identity federation*. |

### 1. Shared secret

```http
POST /{tenant}/oauth2/v2.0/token HTTP/1.1
Host: login.microsoftonline.com
Content-Type: application/x-www-form-urlencoded

client_id={app-id}
&scope=https%3A%2F%2Fgraph.microsoft.com%2F.default
&client_secret={url-encoded-secret}
&grant_type=client_credentials
```

### 2. Certificate (signed JWT assertion)

```http
POST /{tenant}/oauth2/v2.0/token HTTP/1.1
Host: login.microsoftonline.com
Content-Type: application/x-www-form-urlencoded

client_id={app-id}
&scope=https%3A%2F%2Fgraph.microsoft.com%2F.default
&client_assertion_type=urn%3Aietf%3Aparams%3Aoauth%3Aclient-assertion-type%3Ajwt-bearer
&client_assertion={JWT signed with the registered certificate}
&grant_type=client_credentials
```

### 3. Federated credential (workload identity federation)

The request is identical to the certificate one. The difference is where the assertion comes from: it is a token issued to the workload by its own platform. Examples are a Kubernetes service account token or a GitHub Actions OIDC token. Entra ID trusts that token because of the federated identity credential configured on the app.

> **Side note: Managed identity vs federated credential**
>
> If your app runs on Azure (for example Azure Functions, App Service, AKS, VM), use **managed identity** first. It is also secretless and usually simpler than creating a separate app registration with federated credentials.
>
> For an Azure Function with a **system-assigned identity**, you don't "request API permissions" from the Function app UI like a normal app registration. Instead, grant the API permission by assigning the Function identity's **service principal** to an **app role** exposed by your API (Enterprise applications -> API app -> Users and groups -> Add assignment).
>
> Keep federated credentials for workloads outside Azure or CI/CD platforms (GitHub Actions, external Kubernetes, other OIDC issuers).

## Key parameters cheat sheet

| Parameter                            | Notes                                                                                                                                                                      |
| ------------------------------------ | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `tenant`                             | Tenant GUID or domain name in the URL path.                                                                                                                                |
| `client_id`                          | Application (client) ID from the app registration.                                                                                                                         |
| `scope`                              | `<App ID URI>/.default`. You **must** use `.default`, which means "all app permissions already granted for this resource". You can request only **one resource** per call. |
| `grant_type`                         | Always `client_credentials`.                                                                                                                                               |
| `client_secret` / `client_assertion` | The credential. See the authentication options above.                                                                                                                      |

## Errors

On failure, `/token` returns `400 Bad Request` with `error`, `error_description` (contains the `AADSTSxxxxx` code), `error_codes`, `trace_id` and `correlation_id`. A common one is `invalid_scope` (`AADSTS70011`), which you get when you forget `/.default` or ask for more than one resource.

## Takeaways

- Client credentials = **app-only identity**. Authorization comes from **app roles** (admin consent) or a **resource-side ACL**.
- Pick the credential in this order: **managed identity (Azure-hosted) > federated credential (external OIDC) > certificate > secret**.
- Don't parse or validate tokens for APIs you don't own (e.g. Graph). Their format may change, and they may be encrypted.
- Use **MSAL** (`ConfidentialClientApplication.AcquireTokenForClient`) instead of raw HTTP where possible.
