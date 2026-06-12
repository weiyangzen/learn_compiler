# Research: sources/linux/net/sunrpc/xprtrdma/svc_rdma.c

## Purpose

`svc_rdma.c` provides server-side RPC/RDMA module initialization, teardown, tunables, and statistics plumbing. It creates the shared `svcrdma` workqueue, registers the server transport class, and exposes `/proc/sys/sunrpc/svc_rdma` controls for request limits, inline sizes, outbound Read depth, and per-CPU counters.

## Important APIs and Data Structures

- Global tunables include `svcrdma_ord`, `svcrdma_max_requests`, `svcrdma_max_bc_requests`, and `svcrdma_max_req_size`.
- Per-CPU counters include `svcrdma_stat_read`, `svcrdma_stat_recv`, `svcrdma_stat_sq_starve`, and `svcrdma_stat_write`.
- `svcrdma_counter_handler()` formats counter reads and resets a counter on write.
- `svc_rdma_proc_init()` allocates counters and registers the sysctl table.
- `svc_rdma_proc_cleanup()` unregisters sysctls and destroys counters.
- `svc_rdma_init()` and `svc_rdma_cleanup()` are the exported lifecycle hooks used by the module-level RPC/RDMA setup.
- `svcrdma_wq` is the shared workqueue used by asynchronous send and write-context release paths.

## Control Flow

Initialization calls `alloc_workqueue("svcrdma", WQ_UNBOUND, 0)`, initializes per-CPU counters, registers the sysctl table under `sunrpc/svc_rdma`, stores the workqueue pointer, then registers `svc_rdma_class`. Cleanup reverses this order: it unregisters the transport class, tears down proc/sysctl state, clears and destroys the workqueue, and logs module removal.

The sysctl counter handler has two modes. A write resets the associated `percpu_counter` to zero. A read snapshots the positive sum, formats it into a fixed small buffer, honors the caller's file offset, and copies the requested slice to userspace.

## Dependencies

This file depends on kernel sysctl infrastructure, per-CPU counters, workqueues, SUNRPC client/scheduler headers, and the server RPC/RDMA declarations in `linux/sunrpc/svc_rdma.h`. It references `svc_rdma_class`, which is defined in `svc_rdma_transport.c`, and its counters are incremented by receive, send, and RDMA read/write paths in the surrounding files.

## Integration Points

Server transport registration connects this file to the generic SUNRPC server transport registry. `svcrdma_wq` is consumed by `svc_rdma_sendto.c` and `svc_rdma_rw.c` for deferred cleanup. Tunables are read during connection acceptance in `svc_rdma_transport.c` to size queues, credits, inline buffers, and outbound RDMA Read resources. Counters are incremented in `svc_rdma_recvfrom.c`, `svc_rdma_rw.c`, and `svc_rdma_sendto.c`.

## Risks

- Tunable bounds are protocol and resource sensitive; overly large request counts or inline sizes can exceed device QP/CQ capabilities later in accept.
- Workqueue lifetime must cover all queued cleanup work; teardown therefore flushes or drains users elsewhere before destroying `svcrdma_wq`.
- Counter sysctls use a small fixed buffer and manual offset handling, so formatting size and `lenp` updates are important.
- Several legacy unused stat entries remain exposed as zero-valued min/max sysctls for ABI compatibility.

## Test and Build Signals

Build signals include successful compilation with server RPC/RDMA enabled and no unresolved `svc_rdma_class` or counter references. Runtime signals include presence of `/proc/sys/sunrpc/svc_rdma/*`, successful server transport registration, readable/resettable counters, and successful NFS/RDMA server startup. Stress tests should exercise repeated module load/unload, high request concurrency, and cleanup while deferred send/write releases are pending.
