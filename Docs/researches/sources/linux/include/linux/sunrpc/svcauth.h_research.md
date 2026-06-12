# Research: sources/linux/include/linux/sunrpc/svcauth.h

## Purpose
Declares server-side SUNRPC authentication credentials, auth domains, auth flavor operations, status codes, registration APIs, and auth-domain hashing helpers.

## Important APIs/data structures
`struct svc_cred`, `auth_domain`, `enum svc_auth_status`, and `struct auth_ops` are central. APIs initialize/free service credentials, authorize requests, set clients, register/unregister auth flavors, manage UNIX auth domains and gid caches, purge per-net auth state, and hash names or memory.

## Control flow
Server receive processing calls an auth flavor's `accept()` to verify credentials and set request identity/domain. `set_client()` may consult caches or defer requests. After the procedure runs, `release()` signs/encrypts or cleans response state, and credential/domain references are dropped.

## Dependencies
Depends on strings, RPC protocol constants, SUNRPC caches, GSS API, client declarations, hash/stringhash helpers, credentials, modules, RCU, and groups.

## Integration points
Used by `svc_process()`, AUTH_NULL/AUTH_UNIX/GSS server implementations, export/client identity caches, and local client-to-service credential mapping.

## Risks
Credential fields own group info, strings, and GSS mechanism references. Auth status controls whether requests are dropped, denied, completed, or deferred; wrong status mapping can leak access or break clients.

## Test/build signals
NFSD auth tests, UNIX gid cache behavior, RPCSEC_GSS server tests, request deferral under missing cache data, and refcount/RCU diagnostics are key signals.
