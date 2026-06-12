# Research: sources/linux/fs/netfs/main.c

## Purpose
`main.c` is the netfs support module initializer. It exports netfs tracepoints, owns global request/subrequest slabs and mempools, creates proc observability, and initializes embedded FS-Cache support.

## Important APIs/Data Structures
- Defines module metadata and `netfs_debug` module parameter.
- Exports tracepoint `netfs_sreq`.
- Defines `netfs_request_pool`, `netfs_subrequest_pool`, slabs, optional `netfs_io_requests` proc list, and `netfs_proc_lock`.
- Provides proc seq ops for `/proc/fs/netfs/requests`.
- Registers `netfs_init()` with `fs_initcall()` and `netfs_exit()` with `module_exit()`.

## Control Flow
Initialization creates request and subrequest slab caches, initializes mempools, creates `/proc/fs/netfs` and request/stats files when configured, then calls `fscache_init()`. Failures unwind proc entries, mempools, and slabs in reverse order. The requests seq file walks the RCU-protected live request list and prints origin, refs, flags, errors, and coverage. Exit calls `fscache_exit()`, removes proc entries, and tears down pools/slabs.

## Dependencies
Depends on Linux module, mempool, slab, procfs, seq_file, tracepoint, and FS-Cache initialization APIs. Proc request origin strings must match `enum netfs_io_origin`.

## Integration Points
All netfs request allocation in `objects.c` uses the pools initialized here. Proc list updates are inlined from `internal.h`. FS-Cache initialization is nested under netfs initialization so NFS and other netfs clients can use the combined support library.

## Risks
Mempool sizes and slab object sizes affect allocation behavior under memory pressure. Proc list correctness depends on RCU/list locking around request lifetime. Exit removes `fs/netfs` unconditionally, so teardown order must ensure proc readers are gone before slabs are destroyed. Any failure in `fscache_init()` aborts netfs initialization.

## Test/Build Signals
Build is controlled by netfs configuration and trace event generation. Runtime signals include `/proc/fs/netfs/requests`, optional `/proc/fs/netfs/stats`, module parameter `netfs_debug`, successful mempool allocation, and clean init/exit without slab or workqueue warnings.
