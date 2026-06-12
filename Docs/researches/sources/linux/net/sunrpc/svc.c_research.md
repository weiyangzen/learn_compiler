# Research: sources/linux/net/sunrpc/svc.c

## Purpose
`svc.c` implements high-level server-side SunRPC service management and request dispatch. It creates and destroys `svc_serv` instances, manages server thread pools, registers services with rpcbind, allocates request contexts and buffers, dispatches RPC calls to program procedures, and provides helpers for result payloads and path arguments.

## Important APIs/Data Structures
- `struct svc_pool_map` maps CPUs or NUMA nodes to service pools according to global `pool_mode`.
- `struct svc_serv` represents a service instance with programs, pools, transports, timers, payload limits, and thread function.
- `struct svc_pool` tracks worker threads, idle thread list, queued transports, and per-pool counters.
- `struct svc_rqst` represents a worker/request context with argument and response XDR buffers, credentials, pages, transport, and procedure state.
- Exported APIs include `svc_create`, `svc_create_pooled`, `svc_destroy`, `svc_bind`, thread-count helpers, `svc_new_thread`, `svc_exit_thread`, `svc_process`, `svc_generic_init_request`, `svc_generic_rpcbind_set`, `svc_max_payload`, `svc_encode_result_payload`, and `svc_fill_symlink_pathname`.

## Control Flow
Service creation goes through `__svc_create`, which computes version ranges, maximum XDR size, payload limits, transport lists, pool structures, counters, and backchannel state. Pooled services take a reference on the global pool map so worker pools can be distributed globally, per CPU, or per NUMA node.

Thread management allocates a `svc_rqst` in `svc_prepare_thread`, creates a kthread in `svc_new_thread`, optionally pins it to a pool CPU mask, then waits for startup status. `svc_set_num_threads` and `svc_set_pool_threads` add or remove workers, using pool flags to request victim exits.

Request dispatch starts in `svc_process`, which initializes the response XDR buffer, decodes XID and direction, and calls `svc_process_common`. The common path writes the reply header, verifies RPC version, finds the service program, authenticates, initializes the selected request procedure, reserves response space, invokes the program dispatch function, handles errors, authorizes/release auth state, and returns whether a reply should be sent. `svc_send` in `svc_xprt.c` sends successful replies.

## Dependencies
The file depends on service transport APIs, rpcbind client APIs, XDR helpers, server auth, scheduler/thread primitives, page and folio allocation, proc/stat structures, tracepoints, fail injection, and optional backchannel support.

## Integration Points
- `svc_xprt.c` calls `svc_process`, `svc_pool_for_cpu`, `svc_rqst_release_pages`, and service thread wake helpers while handling transports.
- `rpcb_clnt.c` is used for service registration/unregistration through `svc_bind`, `svc_register`, and cleanup paths.
- `svcauth.c` and `svcauth_unix.c` authenticate and authorize requests during `svc_process_common`.
- Server programs provide `svc_program`, `svc_version`, `svc_procedure`, and dispatch callbacks consumed here.

## Risks
- Pool map state is global and only mutable when no pooled service uses it; mode changes during service lifetime are rejected.
- Request dispatch has many error exits that must preserve valid XDR reply state and always release auth credentials.
- Thread teardown relies on service-level locking supplied by callers and pool flags for victim coordination.
- `svc_process_common` authenticates before program/procedure validation to build the proper verifier; changing order can alter protocol behavior.
- Page buffer ownership is split between argument and response arrays, with sentinels relied upon by replacement/release helpers.

## Test/Build Signals
- Build signals include exported service symbols, optional IPv6/backchannel/fail-injection paths, and module parameter handling for `pool_mode`.
- Runtime signals include service creation/destruction, changing thread counts, rpcbind registration/unregistration, successful RPC NULL and non-NULL procedure dispatch, and correct bad program/version/procedure/auth replies.
- Stress tests should cover pooled services, worker idle/wakeup behavior, service shutdown with active requests, UDP rejection for congestion-control-required versions, and large response page handling.
