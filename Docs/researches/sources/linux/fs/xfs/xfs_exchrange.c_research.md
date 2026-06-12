# Research: sources/linux/fs/xfs/xfs_exchrange.c

## Purpose
This file implements XFS range exchange and commit-range ioctls. It exchanges mappings between two regular files, with support for exchanging to EOF, dry runs, freshness checks for commit workflows, quota reservation, realtime allocation-unit alignment, timestamp updates, synchronous persistence, page-cache flushing, and CoW cancellation.

## Important APIs and Data Structures
- `xfs_ioc_exchange_range`, `xfs_ioc_start_commit`, and `xfs_ioc_commit_range` are the userspace ioctl entry points.
- `struct xfs_exchrange` carries the two files, offsets, length, flags, and optional file2 freshness snapshot.
- `struct xfs_commit_range_fresh` is an opaque userspace freshness blob containing fsid, inode number, generation, ctime, mtime, and a magic value.
- `xfs_exchrange_ilock`, `xfs_exchrange_iunlock`, and `xfs_exchrange_estimate` are shared helpers for inode locking and exchange-map resource estimation.
- `struct xfs_exchmaps_req` from `xfs_exchmaps.h` is the lower-level mapping exchange request.

## Control Flow
The ioctl handlers copy and validate userspace arguments, resolve `file1`, and call `xfs_exchange_range`. That routine checks same mount, file type, read/write mode, append state, remap permissions, and timestamp update requirements before wrapping the operation in `file_start_write`. `xfs_exchrange_contents` checks feature support and shutdown state, takes IO and mmap locks for both inodes, prepares the range, performs mapping exchange, removes write-sensitive file privileges, and unlocks.

Preparation validates offsets, length, EOF behavior, file size limits, same-file overlap, allocation-unit alignment, realtime/non-realtime compatibility, direct I/O quiescence, dirty page writeback, freshness, quota attachment, unmap flushing, and speculative CoW cancellation. The mapping stage estimates log reservation, allocates a transaction, locks and joins both inodes, checks forks, reserves quota with one retry after blockgc, performs dry-run exit if requested, updates mtimes/ctimes, calls `xfs_exchange_mappings`, optionally marks the transaction synchronous, commits, and swaps incore sizes for full EOF exchanges.

## Dependencies
This file depends on VFS file and inode helpers, XFS inode locks, transactions, quota, bmap utilities, reflink/CoW helpers, exchange-map internals, realtime bitmap helpers, log forcing, icache, superblock features, tracepoints, and fsnotify.

## Integration Points
It is invoked from XFS ioctl dispatch through `xfs_file_ioctl`. It delegates block-map mutation to `xfs_exchmaps.c`, quota accounting to transaction quota helpers, privilege stripping to VFS helpers, and notification to fsnotify. Reflink integration is explicit because CoW fork preallocations must be canceled before exchanging mappings.

## Risks
Correctness depends on lock ordering across two inodes, IOLOCK/MMAPLOCK coverage, and atomicity between freshness checks and timestamp updates. The code must reject partial allocation-unit exchanges that would move EOF fragments into file middles. Quota reservation uses net and gross deltas and a retry path, so mismatched block counts can cause EDQUOT/ENOSPC behavior or assertion failures. Commit-range freshness depends on ctime/mtime generation behavior and a matching fixed fsid.

## Test and Build Signals
Relevant tests would cover same-file overlap rejection, exchange-to-EOF size swaps, dry-run behavior, commit freshness failure after modifying file2, quota exhaustion retry, realtime extent alignment, reflink CoW cancellation, and O_SYNC/DSYNC persistence. The visible source has a suspicious extra closing brace after the quota retry branch in `xfs_exchrange_mappings`, which would be a build signal to compile this file directly.
