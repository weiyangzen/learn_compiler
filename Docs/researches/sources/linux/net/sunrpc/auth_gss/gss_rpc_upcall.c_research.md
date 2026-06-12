# Research: sources/linux/net/sunrpc/auth_gss/gss_rpc_upcall.c

## Purpose
`gss_rpc_upcall.c` implements an in-kernel SunRPC client for gssproxy over an AF_LOCAL socket. It sends GSSX accept-sec-context calls to `/var/run/gssproxy.sock`, receives exported context/token data and optional service credentials, and manages the per-network-namespace gssproxy RPC client.

## Important APIs and Data Structures
- `gssp_procedures[]` defines the GSSX RPC procedure table using XDR encode/decode routines from `gss_rpc_xdr.h`.
- `gssp_rpc_create()` creates a local transport RPC client for gssproxy program `400112`, version `1`, with NULL auth.
- `init_gssp_clnt()`, `set_gssp_clnt()`, `clear_gssp_clnt()`, and internal `get_gssp_clnt()` manage `sunrpc_net->gssp_clnt` under `gssp_lock`.
- `gssp_call()` performs a synchronous RPC call and normalizes transport/protocol errors.
- `gssp_alloc_receive_pages()` / `gssp_free_receive_pages()` allocate pages for decoded group data.
- `gssp_accept_sec_context_upcall()` is the public acceptor operation.
- `gssp_free_upcall_data()` frees buffers and service credentials.

## Control Flow
`set_gssp_clnt()` creates or replaces the per-net RPC client. For an accept-sec-context operation, the caller supplies input handle/token in `gssp_upcall_data`. The function builds GSSX argument/result structures, optionally includes an existing context handle, allocates receive pages, calls gssproxy synchronously, extracts major/minor status, output context handle, mechanism OID, output token, optional `svc_cred`, and source/target display names, converts principals to hostbased service form when credentials were found, frees temporary decoded XDR allocations, and returns the RPC status.

## Dependencies
This file depends on AF_LOCAL SunRPC transport, generated GSSX XDR routines and constants, SunRPC net namespace state, server auth credential helpers, Linux page allocation, and local socket path `/var/run/gssproxy.sock`.

## Integration Points
Server-side RPCSEC_GSS acceptor code calls `gssp_accept_sec_context_upcall()` when gssproxy handles context establishment. Net namespace initialization calls `init_gssp_clnt()` and gssproxy setup/teardown calls `set_gssp_clnt()` and `clear_gssp_clnt()`. The generated XDR layer provides `gssx_enc_*` and `gssx_dec_*` functions referenced in the procedure table.

## Risks
The AF_LOCAL client is namespace-sensitive; the client disables idle timeout so reconnects occur in the intended filesystem namespace. Error normalization maps connection issues to `-EAGAIN`, affecting retry behavior. The function must retrieve and free decoded data even on errors to avoid leaks. `gssp_hostbased_service()` mutates principal strings in place and drops non-service principals, so callers should not assume raw and hostbased principal fields are identical. Receive page sizing is based on `NGROUPS_MAX * 4` and must remain aligned with XDR decode expectations.

## Test and Build Signals
Build requires generated gssproxy XDR symbols. Runtime signals include successful connection to `/var/run/gssproxy.sock`, successful `GSSX_ACCEPT_SEC_CONTEXT` calls, correct population of `svc_cred`, and retryable errors when gssproxy is absent or not connected. No KUnit tests in this file.
