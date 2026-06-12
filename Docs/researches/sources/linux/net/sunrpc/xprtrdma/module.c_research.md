# Research: sources/linux/net/sunrpc/xprtrdma/module.c

## Purpose
`module.c` is the RPC/RDMA module entry point. It declares module metadata, creates RPC/RDMA tracepoints, and orders initialization and cleanup of RDMA device notification, server-side svc_rdma, and client-side xprt_rdma support.

## Important APIs/data structures
- Module metadata: `MODULE_AUTHOR`, `MODULE_DESCRIPTION`, `MODULE_LICENSE`, and aliases `svcrdma`, `xprtrdma`, and `rpcrdma6`.
- `CREATE_TRACE_POINTS` instantiates RPC/RDMA tracepoints from `trace/events/rpcrdma.h`.
- `rpc_rdma_init()` is the module initializer.
- `rpc_rdma_cleanup()` is the module exit function.
- External lifecycle hooks used here are `rpcrdma_ib_client_register/unregister()`, `svc_rdma_init/cleanup()`, and `xprt_rdma_init/cleanup()`.

## Control flow
- On load, `rpc_rdma_init()` first registers the RDMA `ib_client`, then initializes server-side RDMA, then initializes client-side RPC/RDMA transport support.
- If server-side initialization fails, it unregisters the IB client.
- If client-side initialization fails, it cleans up server-side RDMA and unregisters the IB client.
- On unload, `rpc_rdma_cleanup()` runs in reverse order: client xprt cleanup, server RDMA cleanup, then IB client unregister.

## Dependencies
- Linux module and init infrastructure.
- SunRPC server RDMA declarations from `linux/sunrpc/svc_rdma.h`.
- RPC/RDMA RDMA-device notification declarations from `linux/sunrpc/rdma_rn.h`.
- Local RPC/RDMA declarations in `xprt_rdma.h`.
- Tracepoint definitions in `trace/events/rpcrdma.h`.

## Integration points
- This file is linked into `rpcrdma.o` by the xprtrdma Makefile.
- It coordinates both server and client RPC/RDMA components under a single module lifecycle.
- Module aliases allow userspace module autoloading for service RDMA and client transport names.

## Risks
- Initialization order matters: transports should not expose RDMA operations before device removal notification is registered.
- Cleanup order must reverse initialization so active transports are removed before the IB client disappears.
- Any new initialization stage added to RPC/RDMA must be unwound on each failure path, or partial module load failures will leak registered state.

## Test/build signals
- Build should verify `CREATE_TRACE_POINTS` is defined in only this compilation unit for RPC/RDMA tracepoints.
- Module load should return errors from each failing stage and unwind previous stages.
- Module unload should remove client transport registrations, server RDMA state, and the IB client without leaked devices or tracepoint conflicts.
