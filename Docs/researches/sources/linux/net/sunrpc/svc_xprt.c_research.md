# Research: sources/linux/net/sunrpc/svc_xprt.c

## Purpose
`svc_xprt.c` implements server-side SunRPC transport management. It registers transport classes, creates listeners, queues ready transports to service pools, receives and sends requests, manages temporary connection lifetime, handles deferred cache-dependent requests, destroys transports, and exposes pool transport statistics.

## Important APIs/Data Structures
- `struct svc_xprt_class` describes a transport class and its operations.
- `struct svc_xprt` stores transport state, flags, reference count, service pointer, local/remote addresses, deferred requests, auth cache, and operation table.
- `struct svc_deferred_req` stores a request snapshot while waiting for cache resolution.
- Global `svc_xprt_class_list` is protected by `svc_xprt_class_lock`.
- Exported APIs include class registration, transport creation/find/name helpers, `svc_xprt_enqueue`, `svc_xprt_received`, `svc_recv`, `svc_send`, close/destroy helpers, address helpers, `svc_reserve`, and `svc_pool_stats_open`.

## Control Flow
Transport classes register through `svc_reg_xprt_class`. Listener creation calls `_svc_xprt_create`, which finds a class, takes its module reference, invokes `xpo_create`, stores credentials, adds the transport as permanent, and marks it received so it can be queued when ready.

Providers set readiness flags such as `XPT_CONN`, `XPT_DATA`, `XPT_CLOSE`, `XPT_HANDSHAKE`, or `XPT_DEFERRED` and call `svc_xprt_enqueue`. The enqueue path checks readiness, sets `XPT_BUSY`, selects a service pool, queues the xprt, and wakes an idle thread. `svc_recv` allocates request pages, waits for work, dequeues an xprt, and dispatches to `svc_handle_xprt`.

`svc_handle_xprt` closes dead transports, accepts listener connections, runs handshakes, receives deferred or fresh request data, reserves reply space, sets defer callbacks, records stats, and calls `svc_process`. `svc_send` computes the XDR response length and calls the transport's `xpo_sendto`.

Deferred requests are created by `svc_defer` when cache information is not ready and the request fits the supported shape. Cache revisit calls `svc_revisit`, which either drops the deferred request or queues it back on the xprt for `svc_deferred_recv`.

## Dependencies
The file depends on service definitions from `svc.c`, transport operation tables, socket transport structures, Linux work/sleep/freezer primitives, page allocation, SunRPC cache deferral, auth UNIX cache release, rpcbind unregister through `svc_register`, tracepoints, and optional backchannel support.

## Integration Points
- Transport providers call `svc_xprt_init`, readiness enqueue helpers, and supply `xpo_*` operations.
- Service worker loops call `svc_recv` and get request processing through `svc_process`.
- `svc.c` uses transport create/find/destroy helpers during service startup and shutdown.
- `svcauth_unix.c` can cache auth mappings in `svc_xprt` and release them through `svcauth_unix_info_release`.
- Proc or service status code can use `svc_xprt_names` and `svc_pool_stats_open`.

## Risks
- `XPT_BUSY` is the core serialization bit; incorrect provider manipulation can double queue, lose readiness, or close an active transport.
- Several state checks rely on memory barriers around flags, reserved space, and request slot counts.
- Temporary connection aging and forced address-based close must coordinate with references and service lists.
- Deferred request support only handles limited request layouts; page-backed arguments are not deferred.
- `svc_xprt_release` validates reply reservation and releases pages, slots, contexts, and references; missed calls leak transport or request resources.

## Test/Build Signals
- Build signals include class APIs, module parameter `svc_rpc_per_connection_limit`, optional backchannel code, and seq operations.
- Runtime signals include listener creation, accept of temporary transports, data receive, deferred request revisit, TLS handshake wakeup, transport close/destroy, and pool statistics increments.
- Stress tests should cover per-connection request limits, no idle workers causing `-EBUSY`, temporary connection aging, transport close while queued, and cache deferral timeout/drop paths.
