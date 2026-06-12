# Research: sources/linux/fs/xfs/xfs_bmap_util.c

## Purpose
`xfs_bmap_util.c` provides higher-level block mapping utilities for XFS: extent counting, GETBMAP reporting, delayed allocation punching, EOF block cleanup, file space allocation/free/collapse/insert, flushing before unmap, and legacy whole-file extent swapping.

## Important APIs/Data Structures
- `xfs_fsb_to_db` maps filesystem blocks to disk addresses, accounting for realtime files.
- `xfs_zero_extent` zeroes allocated blocks through the block device.
- `xfs_bmap_count_leaves` and `xfs_bmap_count_blocks` count real extents and btree blocks.
- `xfs_getbmap` formats inode extents for `getbmapx`, including holes, delalloc, prealloc, and shared flags.
- `xfs_bmap_punch_delalloc_range` removes delayed allocation extents from a byte range.
- `xfs_can_free_eofblocks` and `xfs_free_eofblocks` detect and remove post-EOF speculative or delayed blocks.
- `xfs_alloc_file_space`, `xfs_free_file_space`, `xfs_collapse_file_space`, and `xfs_insert_file_space` implement fallocate-style space operations.
- `xfs_flush_unmap_range` flushes and invalidates page cache before unmapping.
- `xfs_swap_extents` exchanges file extents with a temporary inode for defragmentation-style workflows.

## Control Flow
`xfs_getbmap` validates flags, selects the requested fork, flushes data fork delalloc when the caller does not ask to see it, locks the relevant fork, reads extents, reports holes and mapped records until the output is full, and trims shared extents into separate records. EOF cleanup first decides whether post-EOF work is necessary without forcing extent reads, then either punches delayed allocations for preallocated/append files or truncates real post-EOF extents transactionally without updating on-disk size. Space allocation loops over the requested range, computes extent-size-aligned reservations, allocates transactions, reserves extent count, calls `xfs_bmapi_write` with preallocation, and advances until covered. Free/collapse/insert paths flush and unmap ranges, manipulate mappings, and maintain page cache consistency. Extent swapping flushes both files, verifies formats/timestamps/realtime state/quota ids, then either remaps extents via rmap updates or swaps data forks, adjusts block accounting, reflink and CoW fork state, owner metadata, and commits.

## Dependencies
This file depends on XFS bmap/btree/iomap/reflink/rt allocation, transactions and reservations, quota attachment, inode locks, page-cache writeback/invalidation, realtime and zoned allocation helpers, rmap support, getbmap user ABI, and tracepoints.

## Integration Points
It backs user-visible ioctl and fallocate operations, inode inactivation EOF cleanup, writeback error cleanup through delayed allocation punching, defrag/swapext behavior, and block address reporting tools.

## Risks
The code spans many locking domains: IOLOCK, ILOCK, page-cache invalidate locks, transaction joins, and two-inode locking in swapext. Incorrect range rounding can free partial blocks or leave stale delalloc. GETBMAP must present a stable enough view while racing with writeback and reflink. Swapext has strict format, quota, timestamp, reflink, rmap, and realtime restrictions. This snapshot includes apparent duplicated lines and malformed comment text around `xfs_getbmap_full`, EOF comments, swap format checks, and duplicated local declarations in `xfs_swap_extents`, which are build-risk signals.

## Test/Build Signals
Tests should cover getbmap on data/attr/CoW forks, sparse files, delalloc inclusion/exclusion, shared extent flags, EOF speculative prealloc cleanup, fallocate allocation/free/collapse/insert, zoned delalloc punching, realtime files, reflink files, and swapext with matching/mismatching timestamps and formats. Build verification is necessary because visible duplicated declarations/comments could stop compilation.
