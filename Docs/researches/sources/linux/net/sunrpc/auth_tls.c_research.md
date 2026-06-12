# Research: sources/linux/net/sunrpc/auth_tls.c

## Purpose
This file implements the special AUTH_TLS client credential used only to probe a remote RPC peer for RPC-over-TLS support. It sends an `RPC_AUTH_TLS` credential and validates that the server replies with the STARTTLS token.

## Important APIs/Data Structures
- `authtls_ops` registers flavor `RPC_AUTH_TLS` and provides a custom `.ping` implementation.
- `tls_auth` and `tls_cred` are singleton auth and credential objects.
- `tls_probe()` runs a soft RPC task using `tls_cred` and a probe procedure with empty encode/decode callbacks.
- `tls_credops` provides marshal, refresh, validate, and no-op body wrap/unwrap hooks.
- The STARTTLS verifier token is represented by `starttls_token` and `starttls_len`.

## Control Flow
- RPC client creation can call the auth flavor `.ping`, which for AUTH_TLS runs `tls_probe()`.
- `tls_marshal()` encodes an AUTH_TLS credential with zero body and an AUTH_NULL verifier.
- `tls_validate()` decodes a reply verifier flavor, requires AUTH_NULL, then reads an 8-byte opaque field and compares it to `STARTTLS`.
- Successful validation signals that the peer supports RPC-over-TLS negotiation; `-EPROTONOSUPPORT` signals lack of support or wrong token.

## Dependencies
- Uses the SunRPC client task and auth frameworks from `<linux/sunrpc/clnt.h>`.
- Depends on `rpc_run_task()`, `rpc_call_start()`, and generic auth body encode/decode helpers.
- Relies on RPC-over-TLS protocol convention that STARTTLS appears in the reply verifier payload.

## Integration Points
- `rpc_create_xprt()` calls `rpc_ping()`, which dispatches to `cl_auth->au_ops->ping` when present; AUTH_TLS uses that hook.
- Transport setup code can use this flavor to probe before switching to TLS-protected operation.
- The RPC task is marked `RPC_TASK_SOFT | RPC_TASK_SOFTCONN` to avoid hard retry behavior during capability probing.

## Risks
- `authtls_ops.au_name` is `"NULL"` even though the flavor is AUTH_TLS, which can be confusing in diagnostics.
- `tls_validate()` expects an AUTH_NULL verifier followed by exactly the STARTTLS opaque token; any server variation fails as protocol unsupported.
- The encode/decode probe procedure carries no application payload, so all signal is in auth verifier processing.

## Test/Build Signals
- Build coverage requires RPC-over-TLS auth flavor references in the SunRPC client.
- Runtime tests should verify a positive STARTTLS probe, a server with no token returning `-EPROTONOSUPPORT`, and malformed verifier handling.
- Packet traces should show AUTH_TLS credential flavor and STARTTLS response token.
