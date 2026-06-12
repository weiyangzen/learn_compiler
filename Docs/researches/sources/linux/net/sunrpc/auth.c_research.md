# Research: sources/linux/net/sunrpc/auth.c

## Purpose
`auth.c` is the generic SunRPC client authentication layer. It registers authentication flavors, creates per-client `rpc_auth` objects, manages hashed `rpc_cred` caches, binds credentials to RPC tasks, and delegates credential marshalling, verifier validation, and request/response wrapping to flavor-specific `rpc_credops`.

## Important APIs and Data Structures
- `struct rpc_cred_cache` owns the credential hash table, hash size, and per-cache spinlock.
- `auth_flavors[]` is the RCU-protected registry keyed by `rpc_authflavor_t`; built-ins include NULL, UNIX, and TLS, and modules can register more.
- `cred_unused` plus `number_cred_unused` form the global LRU/shrinker list for idle credentials.
- `rpcauth_register()` / `rpcauth_unregister()` install and remove `struct rpc_authops`.
- `rpcauth_create()` resolves pseudoflavors to auth flavors, calls `ops->create()`, and attaches the result to `rpc_clnt`.
- `rpcauth_lookup_credcache()`, `rpcauth_lookupcred()`, and `rpcauth_init_cred()` are the main credential cache helpers exported to auth implementations.
- `rpcauth_marshcred()`, `rpcauth_wrap_req()`, `rpcauth_checkverf()`, `rpcauth_unwrap_resp()`, and `rpcauth_refreshcred()` are the runtime task-facing dispatch points.

## Control Flow
Auth flavor lookup uses RCU, attempts module autoload via `request_module("rpc-auth-%u", flavor)`, then pins the provider module. Auth creation calls into the selected `rpc_authops` and swaps the client auth reference. Credential lookup first scans the cache under RCU, allocates a new credential on miss, then rechecks under the cache lock to avoid duplicates. Dropped credentials either enter the unused LRU if still hashed and up to date, or are unhashed and destroyed. The shrinker prunes old single-reference credentials and enforces `auth_max_cred_cachesize`. RPC task operations are thin dispatchers to the bound credential's operations, so GSS, UNIX, NULL, and TLS can supply different wire behavior behind the same client API.

## Dependencies
This file depends on Linux credential/refcount/list/RCU primitives, module parameters, SunRPC client and auth headers, `authnull_ops`, `authunix_ops`, `authtls_ops`, XDR stream helpers, and tracepoints in `trace/events/sunrpc.h`. It exports symbols for other SunRPC auth modules and consumers.

## Integration Points
`auth_gss.c` registers `RPC_AUTH_GSS` through `rpcauth_register()` and uses the credential cache helpers. RPC client setup calls `rpcauth_create()`. The scheduler/transmit path uses `rpcauth_refreshcred()`, `rpcauth_marshcred()`, wrapper/unwrapper dispatch, and `rpcauth_xmit_need_reencode()`. `rpcauth_get_pseudoflavor()` and `rpcauth_get_gssinfo()` bridge mount/security negotiation with GSS pseudoflavor metadata.

## Risks
Lock ordering spans the global credential LRU lock and per-cache locks; mistakes can race with RCU readers or double-remove credentials. Credential hash sizing is tunable, so bad bounds would affect memory or lookup cost. `put_rpccred()` has subtle hashed/up-to-date state transitions that decide whether cached credentials survive. Auth module autoload and module pinning must remain balanced. The shrinker deliberately only runs with `GFP_KERNEL`; changing that could introduce reclaim recursion or sleeping hazards.

## Test and Build Signals
Build coverage comes from the SunRPC core and configured auth providers. Runtime signals include module parameter parsing for `auth_hashtable_size` and `auth_max_cred_cachesize`, auth module registration failures, tracepoints around RPC auth operations, and behavior of clients using NULL/UNIX/TLS/GSS. No direct KUnit tests are in this file, but GSS reports exercise exported cache and dispatch paths through RPCSEC_GSS integration.
