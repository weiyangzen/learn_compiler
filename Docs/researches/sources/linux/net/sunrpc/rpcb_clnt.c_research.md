# Research: sources/linux/net/sunrpc/rpcb_clnt.c

## Purpose
`rpcb_clnt.c` is the in-kernel rpcbind client. It creates local rpcbind clients, registers and unregisters local RPC services, and performs asynchronous remote port lookups for client transports that need autobinding.

## Important APIs/Data Structures
- `struct rpcbind_args` carries program, version, protocol, port, netid, universal address, owner string, target transport, and completion status.
- `struct rpcb_info` maps a rpcbind version to the `rpc_procinfo` used for lookup fallback.
- `rpcb_program`, `rpcb_version2`, `rpcb_version3`, and `rpcb_version4` describe the rpcbind RPC program and implemented procedures.
- Exported and externally used APIs include `rpcb_create_local`, `rpcb_put_local`, `rpcb_register`, `rpcb_v4_register`, and `rpcb_getport_async`.
- Encoder/decoder pairs include `rpcb_enc_mapping`, `rpcb_dec_getport`, `rpcb_dec_set`, `rpcb_enc_getaddr`, and `rpcb_dec_getaddr`.

## Control Flow
Local setup starts in `rpcb_create_local`, which first tries abstract AF_LOCAL, then pathname AF_LOCAL, then network loopback clients. Shared local clients are tracked in `sunrpc_net` with `rpcb_users`; `rpcb_put_local` shuts them down when the final user drops its reference.

Service registration uses `rpcb_register` for rpcbind v2 SET/UNSET and `rpcb_v4_register` for v4 universal address registration. Both prepare `rpcbind_args`, choose SET or UNSET based on port/address, and call `rpcb_register_call`, which uses `rpc_call_sync` and treats a false rpcbind result as `-EACCES`.

Remote autobind starts in `rpcb_getport_async`. The waiting parent task sleeps on `xprt->binding`; the first task to set the binding bit creates a temporary rpcbind client for the remote server, allocates `rpcbind_args`, selects v2 for IPv4 or v4/v3 fallback for IPv6, and launches a child task through `rpcb_call_async`. `rpcb_getport_done` interprets errors, advances `xprt->bind_index` on unsupported rpcbind versions, sets the transport port on success, and `rpcb_map_release` wakes waiters and frees the map.

## Dependencies
The file depends on SunRPC client creation, task scheduling, xprt state helpers, socket address conversion helpers, XDR stream APIs, tracepoints, per-net `sunrpc_net`, and `xprtsock` transport support. It also uses AF_LOCAL and AF_INET/AF_INET6 address families.

## Integration Points
- Server lifecycle in `svc.c` calls `rpcb_create_local`, `rpcb_register`, `rpcb_v4_register`, and `rpcb_put_local` through service bind and cleanup paths.
- Client transport code calls `rpcb_getport_async` when an RPC transport needs a remote port.
- `sched.c` provides async task execution and binding wait queue wakeups.
- `stats.c` can expose rpcbind procedure counters via `rpcb_program`.

## Risks
- Binding serialization depends on `xprt_test_and_set_binding`, the `binding` wait queue, and `rpcb_map_release`; leaks or missed wakeups can stall all tasks waiting for a port.
- Fallback sequencing differs by address family: IPv6 intentionally avoids rpcbind v2, while IPv4 starts with v2.
- Universal address strings are allocated dynamically and must be freed on both synchronous registration and async lookup failures.
- Local rpcbind clients are shared per net namespace; refcount imbalance can prematurely shut down or leak clients.
- `rpcb_register_call` changes task flags depending on AF_LOCAL use, so connection error behavior differs between set/unset and local/network transports.

## Test/Build Signals
- Build signals include valid rpcbind procedure tables for versions 2, 3, and 4, and successful linkage of `rpcb_getport_async`.
- Runtime signals include successful local rpcbind client creation, SET/UNSET calls for service startup/shutdown, async remote port resolution, IPv6 fallback from v4 to v3, and wakeup of all binding waiters on success or failure.
- Edge tests should cover rpcbind unavailable, unsupported protocol versions, missing remote registrations returning port zero, allocation failure after the parent task has gone to sleep, and service unregister with `address == NULL`.
