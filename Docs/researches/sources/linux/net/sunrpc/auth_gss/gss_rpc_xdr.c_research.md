# Research: sources/linux/net/sunrpc/auth_gss/gss_rpc_xdr.c

## Purpose
This file implements the XDR encoder and decoder pieces used by the in-kernel GSS proxy upcall client for the GSSX `accept_sec_context` operation. It translates kernel-side RPCSEC_GSS context setup state into the GSS proxy RPC wire format, and decodes the proxy response back into kernel objects used by server-side RPCSEC_GSS authentication.

## Important APIs/Data Structures
- Exported entry points are `gssx_enc_accept_sec_context()` and `gssx_dec_accept_sec_context()`, declared in `gss_rpc_xdr.h` for use by the GSS proxy RPC program.
- Core input/output types are `struct gssx_arg_accept_sec_context`, `struct gssx_res_accept_sec_context`, `struct gssx_ctx`, `struct gssx_status`, `struct gssx_option_array`, and the kernel-only `struct gssp_in_token`.
- `gssx_enc_buffer()` and `gssx_dec_buffer()` handle counted opaque fields; decoders either copy into caller-provided buffers or allocate with `kmemdup()`.
- `gssx_dec_linux_creds()` decodes the special `linux_creds_v1` option into `struct svc_cred`, including uid, gid, and supplementary groups.
- Dummy array helpers consume or encode currently unsupported protocol arrays, preserving wire compatibility while exposing only the subset the kernel needs.

## Control Flow
- Encoding begins in `gssx_enc_accept_sec_context()`: it writes call context options requesting a lucid context and exported credentials, optional context and credential handles, token pages, optional channel bindings, delegation request flag, and an empty options array.
- Input token data is not copied into a linear buffer; `gssx_enc_in_token()` writes the length then uses `xdr_write_pages()` over `struct page` arrays.
- The encoder also configures receive pages with `xdr_inline_pages()` so large proxy responses can be received into caller-provided pages.
- Decoding begins by allocating a scratch folio for the XDR stream, then parsing status, optional output context, optional output token, rejecting delegated credentials, and finally decoding options.
- Linux credentials are discovered inside `gssx_dec_option_array()` by matching the option name against `CREDS_VALUE`; unknown options are consumed as opaque buffers.

## Dependencies
- Uses SunRPC XDR stream helpers from `<linux/sunrpc/xdr.h>` and request structures from `<linux/sunrpc/clnt.h>`.
- Depends on `struct svc_cred`, group allocation, and user namespace uid/gid conversion from server auth support.
- Shares protocol constants and structure definitions with `gss_rpc_xdr.h`.
- The higher-level caller is the GSS proxy upcall path in `svcauth_gss.c` and `gss_rpc_upcall.c`.

## Integration Points
- `svcauth_gss_proxy_init()` eventually drives a GSS proxy `accept_sec_context` upcall whose RPC procedure uses these encode/decode callbacks.
- Decoded `struct svc_cred` values flow into `gss_proxy_save_rsc()` and then into the `auth.rpcsec.context` cache.
- The decoded `gssx_ctx` contains exported security context data consumed by GSS mechanism import routines.
- Request/response size macros in the header depend on the fields this file encodes and decodes.

## Risks
- Several dummy decoders intentionally discard unsupported arrays and generally ignore return values while consuming elements; malformed nested unsupported data can still affect stream position and error handling.
- `get_host_u32()` treats Linux credential payload fields as host-endian, which is a protocol-specific exception and easy to break if user-space changes format.
- Credential group decoding allocates `groups_alloc(N)` and must reject inconsistent lengths to avoid overreads or oversized allocations.
- Cleanup paths free partially decoded buffers field-by-field; any future structure expansion needs matching failure cleanup.
- `gssx_enc_call_ctx()` sets the option count to two but does not check the reserve result before assigning `*p`, unlike many other helpers.

## Test/Build Signals
- Build coverage requires `CONFIG_SUNRPC`, RPCSEC_GSS server support, and the GSS proxy upcall pieces that reference these callbacks.
- Runtime signals include successful NFS/RPCSEC_GSS context establishment through gssproxy and correct credential propagation into service requests.
- Negative tests should exercise truncated opaque fields, oversized credential lists, unknown options, absent optional values, and delegated credential rejection.
- KASAN/KMSAN and lockdep are useful around error paths because decoding allocates buffers and group lists before later parse failures.
