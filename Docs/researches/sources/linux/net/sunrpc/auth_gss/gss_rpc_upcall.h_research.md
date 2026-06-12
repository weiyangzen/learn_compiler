# Research: sources/linux/net/sunrpc/auth_gss/gss_rpc_upcall.h

## Purpose
`gss_rpc_upcall.h` declares the kernel interface to the gssproxy RPC upcall client used by server-side RPCSEC_GSS acceptor paths.

## Important APIs and Data Structures
- `struct gssp_upcall_data` carries input context handle/token, output context handle/token, mechanism OID, accepted service credentials, credential-found flag, and GSS major/minor statuses.
- `gssp_accept_sec_context_upcall()` performs the accept-sec-context RPC to gssproxy.
- `gssp_free_upcall_data()` releases buffers and service credential fields held in `gssp_upcall_data`.
- `init_gssp_clnt()`, `set_gssp_clnt()`, and `clear_gssp_clnt()` manage the per-net gssproxy RPC client.

## Control Flow
Consumers fill `gssp_upcall_data` with an incoming handle and token, call `gssp_accept_sec_context_upcall()`, inspect status/output fields, and finally call `gssp_free_upcall_data()`. Net namespace setup initializes the client lock/state; gssproxy availability sets or clears the AF_LOCAL RPC client.

## Dependencies
The header includes SunRPC GSS API definitions, RPCSEC_GSS auth definitions, generated gssproxy XDR types from `gss_rpc_xdr.h`, and SunRPC net namespace state from `netns.h`.

## Integration Points
`gss_rpc_upcall.c` implements these declarations. Server authentication code outside this subset uses them to delegate acceptor context negotiation and credential extraction to gssproxy. Net namespace code calls the client initialization and cleanup helpers.

## Risks
The structure mixes owned buffers, copied OID data, embedded service credentials, and status fields; callers must understand ownership and always free with the matching helper. The header exposes gssproxy transport management to net namespace setup, so locking and lifetime details in the implementation are part of this contract.

## Test and Build Signals
Build signals are successful inclusion by `gss_rpc_upcall.c` and service-side GSS code. Runtime signals include successful gssproxy client setup and accept-sec-context upcalls returning output handles/tokens and credentials.
