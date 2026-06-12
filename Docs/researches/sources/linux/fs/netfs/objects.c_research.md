# Research: sources/linux/fs/netfs/objects.c

## Purpose
`objects.c` manages lifecycle, allocation, reference counting, tracing, and cleanup of netfs I/O requests and subrequests.

## Important APIs/Data Structures
- Exports/internal-provides `netfs_alloc_request()`, `netfs_get_request()`, `netfs_clear_subrequests()`, `netfs_put_request()`, `netfs_put_failed_request()`, `netfs_alloc_subrequest()`, `netfs_get_subrequest()`, and `netfs_put_subrequest()`.
- Uses `struct netfs_io_request`, `struct netfs_io_subrequest`, `struct netfs_io_stream`, mempools, slab caches, work items, RCU, and `struct netfs_inode`.
- Origin determines whether the request uses read or write collection work.

## Control Flow
Request allocation loops until mempool allocation succeeds, zeroes the slab object, initializes metadata, stream lists, waitqueue, flags, refs, and the appropriate collector work item. Optional filesystem `init_request()` can reject the allocation. Cleanup cancels collector work, removes proc linkage, drops subrequests, calls filesystem cleanup, ends cache operations, unpins direct I/O pages, clears rolling buffers, decrements inode I/O count, and frees via RCU. Subrequest allocation also loops on mempool allocation, initializes refs and links, assigns a debug index, and holds a request reference. Put paths trace reference changes and free at zero.

## Dependencies
Depends on mempools/slabs initialized in `main.c`, rolling buffer cleanup, cache resource end operations, netfs operation callbacks, proc helpers, tracepoints, RCU, and optional direct-bvec unpinning.

## Integration Points
Every read/write path begins by allocating a request here; issue paths allocate subrequests here. Collectors and retry paths consume and drop subrequests through this lifetime API.

## Risks
Allocation loops sleep and retry forever rather than failing on transient mempool exhaustion, which is deliberate for kernel I/O but can stall. Reference counts start at two and some flags hold implicit refs; mismatches can leak requests or free while work is active. `netfs_put_failed_request()` assumes a just-allocated request with exactly two refs and warns otherwise. Cleanup cancels collector work that does not carry its own ref, so callers must not race object destruction with queued work.

## Test/Build Signals
Runtime signals include request/subrequest counters in `/proc/fs/netfs/stats`, trace ref events, clean proc request list removal, no RCU/slab use-after-free reports, and successful cleanup after failed `init_request()` paths.
