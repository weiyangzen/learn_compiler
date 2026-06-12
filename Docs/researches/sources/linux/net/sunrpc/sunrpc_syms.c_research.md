# Research: sources/linux/net/sunrpc/sunrpc_syms.c

## Purpose
`sunrpc_syms.c` is the SunRPC core module initialization and teardown file. It initializes per-network-namespace state, core caches, scheduler resources, authentication, pipefs, sysfs/debugfs/sysctl support, and client/server socket transports.

## Important APIs/Data Structures
- `unsigned int sunrpc_net_id` identifies the per-net `struct sunrpc_net` storage and is exported.
- `sunrpc_net_ops` registers per-network-namespace init and exit callbacks with storage sized as `sizeof(struct sunrpc_net)`.
- `sunrpc_init_net` initializes proc entries, UNIX auth caches, pipefs state, client lists, and locks.
- `init_sunrpc` and `cleanup_sunrpc` are the module-level lifecycle functions.

## Control Flow
Per-net initialization runs in order: `/proc/net/rpc`, IP-to-domain cache, UNIX gid cache, pipefs net state, and lock/list initialization. Each failure path unwinds only the resources already created. Per-net exit reverses these resources and warns if clients remain.

Module initialization runs through scheduler mempools/workqueues, RPC auth module setup, cache initialization, per-net registration, rpc_pipefs registration, sysfs setup, debugfs/sysctl setup, and server/client socket transport initialization. Failure labels unwind in reverse order for the stages reached.

Module cleanup reverses runtime setup: sysfs, client/xprt ID cleanup, auth removal, client/server socket transport cleanup, debugfs, pipefs, scheduler mempools, per-net subsystem, auth domain cleanup, optional sysctl unregister, and an RCU barrier for deferred frees.

## Dependencies
The file depends on scheduler initialization, RPC auth initialization, cache infrastructure, per-net operations, pipefs, sysfs/debugfs/sysctl helpers, socket transport init/cleanup functions, auth domain cleanup, and RCU.

## Integration Points
- `rpc_pipe.c`, `stats.c`, and `svcauth_unix.c` provide per-net init/exit components called here.
- `sched.c` provides `rpc_init_mempool` and `rpc_destroy_mempool`.
- Client and server socket transports are brought online by `init_socket_xprt` and `svc_init_xprt_sock`.
- Consumers use exported `sunrpc_net_id` to access `struct sunrpc_net`.

## Risks
- Init and cleanup ordering is critical because later subsystems depend on earlier global state and per-net storage.
- The cleanup path calls `auth_domain_cleanup` after unregistering per-net state and destroying core resources; any remaining auth domains are only warned about, not freed.
- Missing an unwind label or changing order can leak proc entries, caches, pipefs registration, or workqueues.
- `fs_initcall(init_sunrpc)` ensures early initialization before NFS; changing init level can break dependent modules.

## Test/Build Signals
- Build signals include successful module metadata, exported `sunrpc_net_id`, and initcall registration.
- Runtime signals include module/core init without leaks, per-net namespace creation/destruction, `/proc/net/rpc` availability, rpc_pipefs registration, and successful setup of socket transports.
- Teardown tests should check unload or namespace cleanup with no remaining clients, no auth domain warnings, and completion of RCU callbacks.
