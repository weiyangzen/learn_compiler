# Research: sources/linux/fs/ocfs2/alloc.c

## Purpose

`alloc.c` implements OCFS2 extent allocation, extent btree mutation, truncate-log management, deferred deallocation, inline-data conversion, truncate zeroing, and filesystem trim. Its central abstraction is a generic `ocfs2_extent_tree`, allowing the same btree machinery to operate on dinodes, xattr trees, xattr values, indexed-directory roots, and refcount trees through type-specific callbacks.

The file owns the hard parts of extent lifecycle: adding allocated clusters, coalescing adjacent leaf records, splitting extents for unwritten/written/refcount flag changes, removing ranges, shrinking or growing extent-block trees, and preserving parent record ranges while rotations move records between leaves.

## Important APIs/Data Structures

- `struct ocfs2_extent_tree_operations`: per-tree callbacks for last extent-block tracking, cluster accounting, extent-map updates, insertion checks, root extent-list lookup, optional max leaf extent size, and custom contiguousness rules.
- `struct ocfs2_extent_tree`: initialized by `ocfs2_init_*_extent_tree()` helpers and then passed into all generic btree routines.
- `struct ocfs2_path`: a root-to-leaf buffer-head path with `p_node[]`, used for path traversal, journaling, rotations, splits, and removals.
- `struct ocfs2_insert_type`: insertion classification containing split mode, append mode, contiguousness, target index, and tree depth.
- `struct ocfs2_merge_ctxt`: merge classification for split/flag-change operations.
- `struct ocfs2_cached_block_free` and `struct ocfs2_per_slot_free_list`: local deferred-free lists for extent-block metadata and clusters.
- Public btree APIs implemented here include `ocfs2_insert_extent()`, `ocfs2_add_clusters_in_btree()`, `ocfs2_split_extent()`, `ocfs2_change_extent_flag()`, `ocfs2_mark_extent_written()`, `ocfs2_remove_extent()`, `ocfs2_remove_btree_range()`, `ocfs2_num_free_extents()`, path helpers, and neighbor-leaf helpers.
- Public truncate/dealloc/trim APIs include `ocfs2_truncate_log_*()`, `ocfs2_cache_*_dealloc()`, `ocfs2_run_deallocs()`, `ocfs2_zero_range_for_truncate()`, `ocfs2_convert_inline_data_to_extents()`, `ocfs2_commit_truncate()`, `ocfs2_truncate_inline()`, and `ocfs2_trim_fs()`.

## Control Flow

Initialization builds a typed extent tree with `__ocfs2_init_extent_tree()`, selecting callback tables for dinodes, xattr value trees, xattr blocks, dx roots, or refcount blocks. The callbacks point `et_root_el` at the on-disk root list, set max leaf-cluster constraints where needed, and define how root metadata should be journaled.

Extent reads use `ocfs2_read_extent_block()`, which validates metadata ECC, extent-block signature, block number, filesystem generation, record count, and `l_next_free_rec`. Path search is centralized in `__ocfs2_find_path()`, which descends interior records by logical cluster range and either records full paths or returns only the leaf.

Insertion starts in `ocfs2_insert_extent()`: it creates an extent record, runs tree-specific checks, calls `ocfs2_figure_insert_type()` to classify contiguousness/appending/free space, grows the tree with `ocfs2_grow_tree()` if no non-contiguous record slot is available, then calls `ocfs2_do_insert_extent()`. Tree growth either shifts root depth with `ocfs2_shift_tree_depth()` or adds a new rightmost branch with `ocfs2_add_branch()`. Actual leaf updates go through `ocfs2_insert_at_leaf()` or `ocfs2_insert_path()`, with `ocfs2_rotate_tree_right()` making room when the target leaf is full.

Cluster allocation is layered above insertion in `ocfs2_add_clusters_in_btree()`. It checks available extent records and metadata reservations, claims clusters from `data_ac`, journals the tree root, inserts the extent, updates the logical offset, and returns `-EAGAIN` with `RESTART_META` or `RESTART_TRANS` when callers must restart with more metadata or a new transaction. If insertion fails after allocation, it frees claimed clusters back to local or global allocation.

Flag changes and unwritten conversion flow through `ocfs2_change_extent_flag()` and `ocfs2_mark_extent_written()`. They find the existing leaf record, build a replacement `split_rec` with modified flags, and call `ocfs2_split_extent()`. `ocfs2_split_extent()` either replaces a whole record, splits the existing record into left/right pieces, or merges with contiguous neighbors using `ocfs2_try_to_merge_extent()`, `ocfs2_merge_rec_left()`, and `ocfs2_merge_rec_right()`.

Removal starts with `ocfs2_remove_extent()` or the higher-level `ocfs2_remove_btree_range()`. Whole-edge removals call `ocfs2_truncate_rec()` directly; middle removals first call `ocfs2_split_tree()` so the range becomes an edge truncation. Empty slots are normalized by `ocfs2_rotate_tree_left()`, and entire rightmost paths can be unlinked by `ocfs2_remove_rightmost_path()`. `ocfs2_remove_btree_range()` also handles quota freeing, refcount-tree preparation/decrement, truncate-log append for normal clusters, and inode fsync transaction marking.

Truncation uses `ocfs2_commit_truncate()`, which repeatedly walks the rightmost leaf, computes the range beyond the new size, handles empty rightmost paths, locks refcount state if needed, calls `ocfs2_remove_btree_range()`, and reruns until no allocated clusters remain past EOF. `ocfs2_zero_range_for_truncate()` handles partial-cluster zeroing before size changes so later extends cannot expose stale data.

The truncate log batches cluster frees. `ocfs2_truncate_log_append()` appends or coalesces cluster records under the truncate-log inode lock. `__ocfs2_flush_truncate_log()` flushes the journal first to avoid double-free replay hazards, then replays log records into the global bitmap. Recovery copies and clears another slot's truncate log in `ocfs2_begin_truncate_log_recovery()` and re-appends those records locally in `ocfs2_complete_truncate_log_recovery()`.

Deferred block deallocation caches extent-block frees by suballocator type/slot, then `ocfs2_run_deallocs()` later locks the relevant system inodes and frees those bits. During btree growth, `ocfs2_reuse_blk_from_dealloc()` can reuse just-deleted extent blocks from the dealloc context before claiming fresh metadata.

Inline-data handling initializes dinode extent lists, sets inline data, converts inline file contents to one allocated cluster with `ocfs2_convert_inline_data_to_extents()`, and truncates inline byte ranges with `ocfs2_truncate_inline()`. Trim walks the global bitmap in `ocfs2_trim_mainbm()`, scans free bitmap runs in `ocfs2_trim_group()`, issues discard with `ocfs2_trim_extent()`, and coordinates cluster-wide duplicate trim suppression with `ocfs2_trim_fs()`.

## Dependencies

The file depends on Linux VFS, buffer heads, folios/page cache, quotas, block discard, JBD2 journal handles, and OCFS2 subsystems included at the top of the file: inode/dinode definitions, journaling, distributed lock glue, suballocation, local allocation, system files, extent maps, xattrs, refcount trees, block ECC validation, uptodate tracking, and tracepoints.

Key external functions and macros used by this file include `ocfs2_claim_metadata()`, `__ocfs2_claim_clusters()`, `ocfs2_free_clusters()`, `ocfs2_free_suballoc_bits()`, `ocfs2_reserve_new_metadata_blocks()`, `ocfs2_inode_lock()`, `ocfs2_journal_access_*()`, `ocfs2_start_trans()`, `ocfs2_commit_trans()`, `ocfs2_extent_map_*()`, `ocfs2_prepare_refcount_change_for_del()`, `ocfs2_decrease_refcount()`, `ocfs2_map_folio_blocks()`, and the OCFS2 block/cluster conversion helpers.

## Integration Points

- File growth and allocation callers use `ocfs2_add_clusters_in_btree()` and interpret restart reasons to reserve metadata or extend transactions.
- Direct extent manipulation code uses `ocfs2_insert_extent()`, `ocfs2_split_extent()`, `ocfs2_change_extent_flag()`, `ocfs2_mark_extent_written()`, and `ocfs2_remove_extent()`.
- Truncate and hole-punch paths integrate through `ocfs2_remove_btree_range()`, `ocfs2_zero_range_for_truncate()`, `ocfs2_commit_truncate()`, and `ocfs2_truncate_inline()`.
- Mount/shutdown and recovery integrate through `ocfs2_truncate_log_init()`, `ocfs2_truncate_log_shutdown()`, flush scheduling, and truncate-log recovery helpers.
- The generic btree engine is shared by non-file metadata trees through the `ocfs2_init_xattr_*_extent_tree()`, `ocfs2_init_dx_root_extent_tree()`, and `ocfs2_init_refcount_extent_tree()` initializers.
- Cached deallocation bridges btree mutation and later suballocator frees; callers pass a `struct ocfs2_cached_dealloc_ctxt` and must later call `ocfs2_run_deallocs()` outside the sensitive journal/lock section.
- `ocfs2_trim_fs()` is the filesystem-level fstrim entry point and coordinates with OCFS2 trim locks so multiple nodes do not issue identical trim work.

## Risks

- Btree parent range maintenance is subtle. Rotations, cross-leaf merges, and rightmost path deletion must update interior `e_cpos` and `e_int_clusters` correctly or later path lookup can select the wrong leaf.
- Empty extents are only legal in the first leaf slot. Several helpers assume this invariant and use `BUG_ON()` or `mlog_bug_on_msg()` when it is violated.
- Journal credit management is critical. Many paths extend transactions mid-operation; insufficient credits can leave callers needing restart behavior or can abort mutations.
- `last_eb_blk` and `h_next_leaf_blk` are central to rightmost-leaf operations. Incorrect updates can break appends, truncate, and path removal.
- Deferred deallocation must run after locks and journal handles are dropped. Running it too early risks suballocator lock-order deadlocks; forgetting it leaks cached frees.
- Truncate-log flushing deliberately flushes the journal before freeing bitmap clusters to avoid crash-replay double frees. Changing that ordering is high risk.
- Refcounted extent removal needs coordinated refcount-tree locking and extra metadata reservations. Wrong `refcount_tree_locked` handling can deadlock or corrupt shared extents.
- Inline-to-extent conversion has a narrow rollback window after cluster allocation and folio mapping; failures must undo quota and cluster allocation consistently.
- Trim iterates bitmap groups while periodically dropping locks for fairness. Boundary math for the first group is special and easy to get wrong.

## Test/Build Signals

- This file should build with the OCFS2 filesystem and JBD2 enabled; compile coverage should catch prototype drift with `alloc.h`, missing tracepoint declarations, and callback signature mismatches.
- Runtime validation signals include tracepoints such as `trace_ocfs2_insert_extent*`, `trace_ocfs2_remove_extent`, `trace_ocfs2_flush_truncate_log`, and trim/dealloc traces.
- Extent tests should cover appends, sparse inserts, contiguous merges, unwritten-to-written conversion, left/right/middle hole punches, xattr-tree extent limits, and refcounted removals.
- Corruption-handling tests should exercise invalid extent-block signatures, bad `h_blkno`, invalid tree depth, empty interior extent lists, and out-of-range `l_next_free_rec`.
- Recovery tests should cover full truncate-log flush, crash recovery of another slot's truncate log, and duplicate-free avoidance after journal replay.
- Build-only review is not enough for this file; meaningful confidence requires filesystem exercises that mount OCFS2, allocate fragmented files, punch holes, truncate under load, run fstrim, and validate with fsck-like metadata checks.
