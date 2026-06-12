# Research: sources/linux/net/sunrpc/auth_null.c

## Purpose
This file implements the SunRPC client AUTH_NULL authentication flavor. AUTH_NULL carries no credentials and no verifier data, but still participates in the common `rpc_authops` and `rpc_credops` framework used by the RPC client state machine.

## Important APIs/Data Structures
- `authnull_ops` registers the `RPC_AUTH_NULL` flavor with create, destroy, and credential lookup operations.
- `null_auth` is a singleton `struct rpc_auth` with static reference count and NULL flavor slack values.
- `null_cred` is a singleton `struct rpc_cred`, always marked `RPCAUTH_CRED_UPTODATE`.
- `null_credops` provides marshal, refresh, validate, wrap, and unwrap operations.

## Control Flow
- `nul_create()` returns the singleton auth handle and increments its refcount; `nul_destroy()` is intentionally empty.
- `nul_lookup_cred()` ignores the caller credential and returns a reference to `null_cred`.
- `nul_marshal()` encodes an AUTH_NULL credential and AUTH_NULL verifier, both with zero length.
- `nul_refresh()` marks the request credential up to date.
- `nul_validate()` accepts only a reply verifier with flavor AUTH_NULL and zero length.

## Dependencies
- Uses the generic RPC auth framework from `<linux/sunrpc/clnt.h>`.
- Uses `rpcauth_wrap_req_encode` and `rpcauth_unwrap_resp_decode` for the no-op request/response body path.
- Depends on XDR stream helpers for encoding and decoding auth headers.

## Integration Points
- Used by RPC NULL calls, unauthenticated programs, pings, and fallback paths where no stronger authentication is requested.
- The client FSM in `clnt.c` calls into `crmarshal`, `crrefresh`, and `crvalidate` through the generic auth layer.

## Risks
- The singleton credential has a static refcount initialized to two; changes to generic credential lifetime rules need to preserve singleton semantics.
- Reply verifier validation is deliberately strict; servers returning a non-NULL verifier for AUTH_NULL will fail client-side validation.
- Slack values are minimal, so any future addition to AUTH_NULL wire data must update sizing.

## Test/Build Signals
- Build coverage comes with core SunRPC client support.
- Runtime signals include successful RPC NULL ping and unauthenticated calls.
- Negative tests should cover malformed reply verifier flavor and nonzero verifier length.
