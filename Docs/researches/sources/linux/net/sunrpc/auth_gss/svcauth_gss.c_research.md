# Research: sources/linux/net/sunrpc/auth_gss/svcauth_gss.c

## Purpose
This file implements server-side RPCSEC_GSS authentication for SunRPC. It handles RPCSEC_GSS context creation, request authentication, sequence-window replay checks, payload unwrap/wrap for integrity and privacy services, GSS proxy integration, and per-network-namespace cache/proc lifecycle.

## Important APIs/Data Structures
- `struct gss_svc_data` is per-request auth state containing the decoded wire credential, reply body offset, cached context pointer, sequence number, and scratch checksum buffer.
- `struct rsi` backs the `auth.rpcsec.init` cache for legacy userspace context-init upcalls keyed by input handle and token.
- `struct rsc` backs the `auth.rpcsec.context` cache keyed by context handle and containing `struct svc_cred`, sequence data, and imported `struct gss_ctx`.
- `struct gss_svc_seq_data` stores a 128-entry replay window with `sd_max`, bitmap, and spinlock.
- Exported APIs include `svcauth_gss_flavor()` and `svcauth_gss_register_pseudoflavor()`.
- Netns lifecycle entry points are `gss_svc_init_net()`, `gss_svc_shutdown_net()`, `gss_svc_init()`, and `gss_svc_shutdown()`.

## Control Flow
- `svcauth_gss_accept()` decodes the RPC_AUTH_GSS credential body, validates version and procedure, and routes init/continue-init, data, or destroy requests.
- Context init first verifies a NULL call verifier, then either uses legacy `rsi` cache upcalls or synchronous gssproxy via `svcauth_gss_proxy_init()`.
- Legacy init stores input handle/token in `rsi`, waits for userspace to fill major/minor status plus output handle/token, then encodes `rpc_gss_init_res`.
- Proxy init copies the incoming token into pages, calls `gssp_accept_sec_context_upcall()`, saves complete contexts into the `rsc` cache, and replies with the proxy output token.
- Data and destroy requests search the `rsc` cache by context handle, verify the request verifier MIC, check sequence number replay, and then act on the procedure.
- Data requests encode the reply verifier, install the service credential, unwrap incoming integrity/privacy payloads when requested, and remember context state for reply wrapping.
- `svcauth_gss_release()` wraps reply payloads for integrity or privacy after the service procedure encodes its result, then releases auth domains, groups, and cache references.

## Dependencies
- Uses generic SunRPC cache APIs from `cache.c` for `rsi` and `rsc`.
- Depends on GSS mechanism APIs such as `gss_import_sec_context()`, `gss_verify_mic()`, `gss_get_mic()`, `gss_wrap()`, `gss_unwrap()`, and `gss_delete_sec_context()`.
- Integrates with service auth core via `struct auth_ops` and `svc_auth_register()`.
- Uses gssproxy helpers from `gss_rpc_upcall.h`, per-net storage from `netns.h`, and tracepoints from `<trace/events/rpcgss.h>`.
- Procfs support exposes `use-gss-proxy` and `gss_krb5_enctypes` when `CONFIG_PROC_FS` is enabled.

## Integration Points
- NFS server and other SunRPC services call into this module through the registered `RPC_AUTH_GSS` service auth flavor.
- Export security lookups use `find_gss_auth_domain()` and `svcauth_unix_set_client()` so GSS credentials can map to service authorization domains.
- Context init and data exchange depend on userspace helpers: legacy rpc.gssd-style cache channel or gssproxy.
- Per-net `sunrpc_net` fields `rsi_cache`, `rsc_cache`, `use_gss_proxy`, `use_gssp_proc`, and `gss_krb5_enctypes` are initialized and destroyed here.

## Risks
- Sequence replay logic is security-critical; incorrect bitmap/window updates can allow replay or incorrectly drop valid requests.
- Context handle lifetime depends on cache refs, RCU callbacks, and explicit unhash on destroy; leaks or premature frees can affect authentication state.
- Privacy wrapping manipulates XDR head/tail buffers and page slack directly, so size and alignment mistakes can corrupt replies.
- `set_gss_proxy()` allows only one transition from undefined to selected mode; deployments that mix legacy and proxy flows can hit `-EBUSY`.
- Proxy token page copying spans inline and page-backed request data; boundary arithmetic must stay consistent with XDR stream positioning.
- Negative cache entries, upcall timeouts, and malformed credential bodies have multiple return statuses (`SVC_DENIED`, `SVC_CLOSE`, `SVC_GARBAGE`, `SVC_DROP`) that alter client-visible behavior.

## Test/Build Signals
- Build signals include configurations with `CONFIG_PROC_FS`, `CONFIG_SUNRPC_GSS`, and gssproxy support.
- Runtime tests should cover RPC_GSS init, continue-init, data with none/integrity/privacy services, destroy, stale context, and replayed sequence numbers.
- Tracepoints such as `rpcgss_svc_mic`, `rpcgss_svc_seqno_low`, `rpcgss_svc_unwrap_failed`, and `rpcgss_svc_authenticate` are primary diagnostic signals.
- Interoperability with krb5 NFS exports and gssproxy is the key integration test.
