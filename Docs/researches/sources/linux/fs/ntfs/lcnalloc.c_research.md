# Research: sources/linux/fs/ntfs/lcnalloc.c

## Purpose

`lcnalloc.c` implements NTFS cluster allocation and deallocation against the volume LCN bitmap. It allocates physical clusters according to NTFS MFT-zone/data-zone policy, builds runlists for new allocations, frees runlist-described clusters, updates free/dirty-cluster accounting, and optionally issues discard after frees.

## Important APIs/Data Structures

- `ntfs_cluster_alloc()` allocates clusters and returns a newly allocated `struct runlist_element` array or an error pointer.
- `ntfs_cluster_free_from_rl_nolock()` clears bitmap bits for every real LCN run in a supplied runlist while the caller already holds the LCN bitmap write lock.
- `__ntfs_cluster_free()` frees clusters in an inode runlist from a start VCN for a count, with rollback support.
- Internal helper `max_empty_bit_range()` finds the largest free-bit run in a bitmap buffer.
- Important volume fields used include `lcnbmp_ino`, `lcnbmp_lock`, `free_waitq`, `free_clusters`, `dirty_clusters`, `nr_clusters`, `mft_lcn`, `mft_zone_start`, `mft_zone_end`, `mft_zone_pos`, `data1_zone_pos`, `data2_zone_pos`, and `lcn_empty_bits_per_page`.
- Runlist sentinels and special LCN values matter: sparse/hole entries are skipped, allocation terminators are either `LCN_ENOENT` or `LCN_RL_NOT_MAPPED`, and negative LCN states represent non-real allocations.

## Control Flow

Free from explicit runlist:

1. `ntfs_cluster_free_from_rl_nolock()` waits until the volume free-cluster count is known.
2. It scans each runlist element until the terminator.
3. Negative LCN entries are skipped.
4. Real LCN runs are cleared in the LCN bitmap with `ntfs_bitmap_clear_run()`.
5. The volume free-cluster counter is incremented by the number of freed real clusters.

Allocation:

1. `ntfs_cluster_alloc()` validates VCN, LCN, zone, and count arguments.
2. It enters NOFS allocation context, waits for free-cluster accounting, and locks `vol->lcnbmp_lock` for writing.
3. It subtracts dirty delayed-allocation clusters unless allocation is for deallocation accounting.
4. It chooses an initial search zone and position from a caller hint or volume zone cursors.
5. It scans bitmap folios by zone, using `lcn_empty_bits_per_page` to skip full pages where possible.
6. When not following a specific guess, it uses `max_empty_bit_range()` to jump to a likely free run.
7. For each free bit, it marks the bit allocated, marks the folio dirty, decrements free clusters, updates empty-bit summaries, and appends/coalesces a runlist entry.
8. If the requested count is satisfied, it updates the current zone cursor and terminates the runlist.
9. If a zone is exhausted, it performs a second pass over the skipped prefix, switches among MFT zone, data zone 1, and data zone 2, or shrinks the MFT zone for data allocations.
10. On error, it rolls back any allocated clusters through `ntfs_cluster_free_from_rl_nolock()`, frees the temporary runlist, clears dirty-cluster accounting for allocation failure, unlocks, and returns an error pointer.

Free from inode runlist:

1. `__ntfs_cluster_free()` validates arguments, waits for free-cluster accounting, and locks the LCN bitmap unless called for rollback.
2. It finds the start VCN in the inode runlist, mapping unmapped fragments as needed.
3. It clears bitmap bits for real LCN runs while counting both total processed clusters and real freed clusters.
4. On success, it increments free-cluster accounting and unlocks.
5. If discard is enabled, it walks the freed runs again and issues aligned block discard requests.
6. On error after freeing any real clusters, it recursively calls itself in rollback mode to restore the bitmap, sets volume errors if rollback fails, and returns the original error.

## Dependencies

- Includes `<linux/blkdev.h>`, `lcnalloc.h`, `bitmap.h`, and `ntfs.h`.
- Uses bitmap helpers such as `ntfs_bitmap_clear_run()` and `ntfs_bitmap_set_bits_in_run()`.
- Uses folio/page-cache APIs to read and modify the LCN bitmap attribute.
- Uses volume accounting helpers and state predicates such as `NVolFreeClusterKnown()`, `ntfs_inc_free_clusters()`, `ntfs_dec_free_clusters()`, `ntfs_set_lcn_empty_bits()`, `NVolDiscard()`, and `NVolSetErrors()`.
- Uses runlist/attribute helpers such as `ntfs_attr_find_vcn_nolock()` and `ntfs_map_runlist_nolock()`.
- Uses block-layer discard through `blkdev_issue_discard()`.

## Integration Points

- `iomap.c` uses allocation-related cluster accounting indirectly when turning holes into delayed allocations and mapping clusters for writeback/direct I/O.
- Attribute growth and mapping code can call `ntfs_cluster_alloc()` to materialize physical clusters.
- Truncation, sparse conversion, rollback, and deletion paths can call `ntfs_cluster_free()` or `__ntfs_cluster_free()` to release physical storage.
- The volume LCN bitmap inode is both metadata source and update target; this file coordinates bitmap folios and volume counters.

## Risks

- The allocation loop is stateful across zones, passes, folios, hints, and runlist growth; off-by-one errors can allocate outside a zone or skip free clusters.
- Bitmap changes and free-cluster counters must remain consistent across normal completion and rollback.
- Error recovery is critical. A rollback failure explicitly leaves inconsistent metadata and sets the volume errors flag.
- The function assumes the LCN bitmap is locked across rollback so no other allocator can reuse partially freed clusters.
- `max_empty_bit_range()` returns a start position, not a length; callers must keep scanning and setting individual bits.
- Discard alignment uses block discard granularity; incorrect alignment could skip discard or target the wrong sector range.
- `ntfs_cluster_free_from_rl_nolock()` increments `nr_freed` in the `else` branch, so auditing should verify whether accounting is correct when bitmap clearing succeeds versus fails.

## Test/Build Signals

- Build signals include correct declarations from `lcnalloc.h` and compatibility with folio, bitmap, and block discard APIs.
- Allocation tests should cover MFT zone allocation, data zone allocation, caller-supplied hints, contiguous allocation, MFT-zone shrinking, ENOSPC rollback, and allocations crossing bitmap folio boundaries.
- Free tests should cover sparse runs, partially freeing from inside a run, count-limited frees, freeing to end of runlist, unmapped runlist fragments, rollback on bitmap errors, and discard-enabled volumes.
- Metadata checks should compare LCN bitmap bits, free-cluster counters, dirty-cluster counters, and returned runlists after each operation.
