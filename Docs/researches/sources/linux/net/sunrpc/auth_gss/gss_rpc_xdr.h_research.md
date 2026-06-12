# Research: sources/linux/net/sunrpc/auth_gss/gss_rpc_xdr.h

## Purpose
This header defines the kernel-side representation of the GSSX RPC protocol subset used for GSS proxy upcalls. It exposes the accept-sec-context XDR callbacks and provides size estimates used by the SunRPC client layer to allocate call and reply buffers.

## Important APIs/Data Structures
- Protocol aliases map GSSX opaque/string/OID fields to `struct xdr_netobj` via `gssx_buffer`, `utf8string`, and `gssx_OID`.
- Structures model GSSX protocol records: `gssx_option`, `gssx_status`, `gssx_call_ctx`, `gssx_name`, `gssx_cred`, `gssx_ctx`, and `gssx_cb`.
- `struct gssp_in_token` is explicitly kernel-local and carries a token as pages plus base and length rather than as a protocol-defined object.
- `struct gssx_arg_accept_sec_context` and `struct gssx_res_accept_sec_context` are the primary request and response containers.
- Public callbacks are `gssx_enc_accept_sec_context()` and `gssx_dec_accept_sec_context()`. Other GSSX procedure callbacks are defined as `NULL` because this module implements only accept-sec-context.

## Control Flow
- Callers populate `gssx_arg_accept_sec_context`, including call context, optional handles, input token pages, output receive pages, and option arrays.
- The RPC client procedure table uses the declared encoder/decoder for accept-sec-context and the size macros to size XDR buffers.
- The response object receives status, optional context handle, optional output token, and an option array that may contain decoded Linux credentials.

## Dependencies
- Includes SunRPC XDR, client, and socket transport headers because the encoder/decoder signatures use `struct rpc_rqst`, `struct xdr_stream`, and RPC transport types.
- Shares constants `LUCID_OPTION`, `LUCID_VALUE`, `CREDS_OPTION`, and `CREDS_VALUE` with `gss_rpc_xdr.c`.
- Used by GSS proxy client code and server RPCSEC_GSS setup logic.

## Integration Points
- The header is the contract between the GSS proxy RPC program definitions and the server auth code in `svcauth_gss.c`.
- Size macros such as `GSSX_ARG_accept_sec_context_sz` and `GSSX_RES_accept_sec_context_sz` influence request allocation and receive slack.
- `struct gssx_res_accept_sec_context.options` is how proxy-returned Linux credentials are made visible to the server-side context cache path.

## Risks
- Many size constants are estimates or "somewhat arbitrary"; underestimation can cause encode/decode failures or force page-based response handling.
- Defining unimplemented callbacks as `NULL` makes procedure table setup compact but requires callers not to invoke unsupported operations.
- The header deliberately models only a subset of GSSX structures; adding new proxy features requires updating both structures and XDR logic together.
- `CREDS_VALUE` and `LUCID_VALUE` string constants include C string terminators when `sizeof()` is used, so producer and consumer must agree on exact lengths.

## Test/Build Signals
- Compile failures here usually surface in GSS proxy RPC program setup or `gss_rpc_xdr.c`.
- Functional signals are successful gssproxy negotiation and correct buffer sizing for large input/output tokens.
- Tests should include builds with and without debug enabled, and runtime context setup with credentials and lucid context export enabled.
