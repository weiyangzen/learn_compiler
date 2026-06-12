# Research: sources/linux/include/linux/netfs.h

## Purpose
Declares the network filesystem helper library interface for coordinating page-cache, direct, unbuffered, server, and cache I/O across network filesystems.

## Important APIs/Data Structures
`netfs_inode` wraps a VFS inode with netfs ops, cache cookie, writeback lock, remote size, zero point, and I/O counters. `netfs_group` and `netfs_folio` track dirty grouping and folio private metadata. `netfs_io_request`, `netfs_io_subrequest`, and `netfs_io_stream` model compound I/O split across server/cache streams. `netfs_request_ops` is the filesystem callback table; `netfs_cache_ops` is the cache backend callback table. Public APIs cover read/write iterators, single-object I/O, address-space operations, VMA faults, subrequest lifetime/progress, I/O exclusion counters, folio queue buffers, and safe size accessors.

## Control Flow
High-level read/write helpers allocate a request, split it into subrequests, choose sources/destinations such as server or cache, issue callbacks through netfs/cache ops, collect completion state, update folios and sizes, and release references. Inline size helpers use seqcounts, preemption control, or acquire/release operations depending on architecture/configuration.

## Dependencies
Depends on workqueues, VFS inode/address-space/page-cache APIs, `iov_iter`, rolling buffers, folios, optional fscache, memory pools, atomics, wait queues, and architecture word-size/preemption behavior.

## Integration Points
Used by network filesystems such as NFS/Ceph/AFS-style clients to share caching and I/O orchestration. It integrates with fscache, writeback, direct I/O, mmap page faults, and filesystem-specific request ops.

## Risks
Request/subrequest lifetimes, flags, and retry paths are complex and concurrency-heavy. Size and zero-point updates require `inode->i_lock` where documented. Misusing folio private tags can corrupt cache/writeback state. Callback implementations must honor iterator lifetime and completion conventions.

## Test/Build Signals
Build with and without fscache, 32-bit/SMP/preempt combinations, and netfs users. Tests should cover buffered read/write, direct and unbuffered I/O, cache hits/misses, short transfers, retry paths, folio invalidation/release, writeback, and inode eviction waiting for outstanding I/O.
