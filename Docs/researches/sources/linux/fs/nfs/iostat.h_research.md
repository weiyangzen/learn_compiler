# Research: sources/linux/fs/nfs/iostat.h

## Purpose
`iostat.h` defines per-mount NFS client I/O statistics storage and inline update helpers. It is a lightweight wrapper around per-CPU counters used by NFS procedure and I/O code to count events and bytes without global contention.

## Important APIs/Data Structures
- `struct nfs_iostats` contains `bytes[__NFSIOS_BYTESMAX]` and `events[__NFSIOS_COUNTSMAX]`, cacheline-aligned for per-CPU use.
- `nfs_inc_server_stats()` increments an event counter for a `struct nfs_server`.
- `nfs_inc_stats()` maps an inode to its server and increments an event counter.
- `nfs_add_server_stats()` and `nfs_add_stats()` add byte counts.
- `nfs_alloc_iostats()` allocates a per-CPU `struct nfs_iostats`.
- `nfs_free_iostats()` frees a non-null per-CPU stats object.

## Control Flow
Callers update counters directly on the current CPU through `this_cpu_inc()` or `this_cpu_add()`. Allocation is intentionally a macro so the kernel allocation tagging system can account this object type separately.

## Dependencies
The header depends on Linux per-CPU allocation APIs, cacheline alignment macros, and counter enum definitions from `linux/nfs_iostat.h`. It also relies on `NFS_SERVER(inode)` being available from included NFS filesystem headers in consumers.

## Integration Points
`nfs3proc.c` uses `nfs_inc_stats()` when asynchronous RPCs hit `-EJUKEBOX` and must delay. Wider NFS code can allocate one stats object per server/mount and expose the counters through proc or mount statistics paths declared elsewhere.

## Risks
These helpers assume `server->io_stats` is valid when counters are updated. Missing allocation or premature free would be a per-CPU memory fault. Counter indexes must match the enum ranges in `linux/nfs_iostat.h`.

## Test/Build Signals
Build signals include successful compilation of files that include `iostat.h`. Runtime signals include nonzero NFS event/byte counters under read/write/readdir workloads and no counter corruption when many CPUs perform concurrent NFS I/O.
