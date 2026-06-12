# Research: sources/linux/fs/xfs/xfs_rtalloc.c

## Purpose
`xfs_rtalloc.c` implements realtime extent allocation, realtime bitmap/summary metadata updates, realtime growfs, realtime mount/unmount metadata initialization, free-extent recounting, and allocation integration with bmap.

## Important APIs/Data Structures
- `struct xfs_rtalloc_args` is used throughout to carry mount, transaction, realtime group, and buffer-cache context into bitmap/summary helpers.
- `xfs_rtany_summary`, `xfs_rtallocate_extent_block`, `xfs_rtallocate_extent_exact`, `xfs_rtallocate_extent_near`, and `xfs_rtallocate_extent_size` search realtime summary/bitmap metadata for suitable free extents.
- `xfs_rtallocate_range` marks a selected realtime extent allocated and updates summary records for split free extents.
- `xfs_growfs_rt`, `xfs_growfs_rtg`, `xfs_growfs_rt_bmblock`, and helpers grow realtime groups, bitmap/summary inodes, realtime superblock state, and free extent counters.
- `xfs_rtmount_readsb`, `xfs_rtmount_init`, `xfs_rtmount_inodes`, and `xfs_rtunmount_inodes` manage mount-time realtime metadata.
- `xfs_rtallocate_rtgs`, `xfs_rtallocate_rtg`, `xfs_rtallocate_adjust_for_busy`, and `xfs_bmap_rtalloc` connect realtime allocation to bmap requests and busy extent handling.

## Control Flow
Allocation starts from bmap through `xfs_bmap_rtalloc`, which aligns the request to realtime extent size and any extent-size hint, derives min/max realtime extents and product alignment, tries adjacent hints, and calls either single-RTG or multi-RTG allocation. The allocator searches near a hint first, then searches by size using summary levels, adjusts around busy extents for rtgroups, marks the selected range allocated in bitmap/summary metadata, updates free extent counters, and returns the physical realtime block and length. If hint alignment causes `-ENOSPC`, it retries without the larger alignment.

## Dependencies
This file depends on realtime bitmap helpers, bmap allocation, transaction reservations, superblock updates, realtime group and metadata inode management, buffer cache, quota, health reporting, zoned allocation, rmap/refcount realtime btrees, reflink extent-size checks, and metadata reservation initialization.

## Integration Points
Bmap calls `xfs_bmap_rtalloc` for realtime inode allocation. Mount code calls realtime initialization and metadata inode loading. Growfs ioctl handling calls `xfs_growfs_rt`, which updates superblocks and may create/grow realtime groups. Reflink, rmap, refcount, quota, and zoned features constrain which realtime geometries are valid and how allocation/grow behave.

## Risks
Realtime summary and bitmap metadata must stay synchronized when allocating or growing; a mismatch causes allocation corruption. Growfs uses fake mount structures to compute future geometry and transaction reservations, so fields must be copied/recomputed carefully. Rtgroup and pre-rtgroup paths have different lock and transaction-join timing. Busy extent handling can force log flushes and retries. Feature constraints reject some combinations, such as quotas/rmap/reflink without rtgroups and reflink realtime extent sizes larger than one fsblock.

## Test/Build Signals
Signals include realtime mount with valid/invalid rtdev, allocation near hints and by size, extent-size-hint retry behavior, busy extent trimming and flushing, growfs over existing and new rtgroups, zoned realtime grow, free-extent recounts, realtime superblock read/write, and feature-combination rejection for quota/rmap/reflink.
