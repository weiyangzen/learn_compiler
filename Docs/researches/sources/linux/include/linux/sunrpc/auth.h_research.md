# Research: sources/linux/include/linux/sunrpc/auth.h

## Purpose
Declares the SUNRPC client authentication framework, credential cache contracts, auth flavor operations, and request wrapping hooks.

## Important APIs/data structures
`struct auth_cred`, `struct rpc_cred`, `struct rpc_auth`, `struct rpc_authops`, and `struct rpc_credops` are central. APIs register auth flavors, create/release auth handles, look up and manage credentials, marshal/check verifiers, wrap/unwrap requests and replies, refresh credentials, and manage credential caches.

## Control flow
A client creates an `rpc_auth` from a pseudoflavor, looks up an `rpc_cred` for a task, marshals credentials before transmit, optionally wraps request data, validates the reply verifier, unwraps the response, and refreshes or invalidates credentials when needed.

## Dependencies
Depends on RPC scheduler tasks, message protocol constants, XDR streams, credentials, refcounts, RCU, uid/gid types, and GSS info definitions.

## Integration points
Used by `rpc_clnt` call setup, AUTH_NULL/AUTH_UNIX/TLS/GSS implementations, NFS client security, and transport security policy negotiation.

## Risks
Credential lifetime uses refcounts and RCU; stale, negative, or unrefcounted credentials can cause authentication failures or use-after-free. Slack estimates and wrap/unwrap hooks must match XDR buffer layout.

## Test/build signals
Builds with auth flavors enabled, NFS mounts under AUTH_SYS and RPCSEC_GSS, credential refresh tests, KASAN/RCU checks, and auth retry counters are important signals.
