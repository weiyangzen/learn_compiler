# Research: sources/linux/fs/xfs/xfs_zone_gc.c

## Purpose
This file implements garbage collection for XFS zoned realtime storage. GC evacuates live extents from partially used zones into reserved target zones so empty victim zones can be reset and returned to the free pool.

## Important APIs/data structures
Public APIs are `xfs_zoned_need_gc`, `xfs_zone_gc_reset_sync`, `xfs_zone_gc_start`, `xfs_zone_gc_stop`, `xfs_zone_gc_wakeup`, `xfs_zone_gc_mount`, and `xfs_zone_gc_unmount`. Internal structures include `struct xfs_zone_gc_data`, `struct xfs_gc_bio`, and `struct xfs_zone_gc_iter`. Constants include `XFS_GC_BUF_SIZE`, `XFS_GC_NR_BUFS`, and `XFS_ZONE_GC_RECS`.

## Control flow
The GC thread runs `xfs_zoned_gcd`. It handles pending zone resets, finishes completed writes and reads in order, starts new chunks when GC is needed, selects victim zones from reclaim buckets, queries and sorts rmap records by inode/offset, reads live data into a scratch ring, allocates target blocks from reserved capacity, writes to a GC zone, and remaps completed data through `xfs_zoned_end_io`. Empty zones are flushed, log-forced, reset or discarded, marked free, and made available to waiters.

## Dependencies
The implementation depends on XFS rtrmap btrees, realtime groups, inode lookup, zoned allocation/remap functions, block zone reset/discard/append support, biosets, folios, writeback stats, errortags, kthreads, freezer support, and mount free counters.

## Integration points
Space reservation wakes the GC thread when available space runs low. Zoned allocation marks reclaimable and reset candidates. Mount creates and parks the GC thread; rw mount starts it; unmount stops it. The remap path shares normal write completion logic to preserve data fork updates.

## Risks
GC is race-heavy: speculative copies can lose to user writes, rmap iteration must not reclaim metadata or non-RT regular files, and reserved-pool accounting must avoid deadlocks with writers. Reset ordering requires cache flush and log force so a reset cannot hit blocks still needed after recovery. Reflink is noted as incompatible with the current duplication behavior.

## Test/build signals
Exercise low-space GC, victim selection buckets, partial-zone evacuation, concurrent user writes during GC, reset error injection via `XFS_ERRTAG_ZONE_RESET`, mount recovery with stolen open GC zones, and stop/park/unmount sequencing.
