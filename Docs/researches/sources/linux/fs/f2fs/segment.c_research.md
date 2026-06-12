# Research: sources/linux/fs/f2fs/segment.c

## Purpose

`segment.c` implements the F2FS segment manager's runtime behavior: current-segment allocation, SIT validity accounting, dirty/prefree segment transitions, discard/trim scheduling, flush merging, atomic-write commit replacement, data/node/meta write placement, checkpoint summary I/O, and segment-manager construction/destruction. It is the operational companion to `segment.h`, turning the segment/SIT/curseg metadata model into mount-time recovery, write-path allocation, checkpoint flushing, and background cleanup.

## Important APIs and Data Structures

- Atomic write APIs: `f2fs_abort_atomic_write()`, `f2fs_commit_atomic_write()`, `__replace_atomic_write_block()`, and `__complete_revoke_list()` move valid blocks from the COW inode into the target inode and maintain a revoke list for rollback.
- Balancing and checkpoint pressure APIs: `f2fs_need_SSR()`, `f2fs_balance_fs()`, and `f2fs_balance_fs_bg()` decide when to prefer SSR, foreground/background GC, cache shrinking, and checkpointing.
- Flush APIs: `f2fs_issue_flush()`, `f2fs_create_flush_cmd_control()`, `f2fs_destroy_flush_cmd_control()`, and `f2fs_flush_device_cache()` issue block-device cache flushes directly or through a merge thread.
- Discard/trim APIs: `f2fs_clear_prefree_segments()`, `f2fs_trim_fs()`, `f2fs_issue_discard_timeout()`, `f2fs_start_discard_thread()`, `f2fs_stop_discard_thread()`, and `f2fs_drop_discard_cmd()` manage realtime discard, fstrim, umount discard, and zoned reset commands.
- SIT and dirty segment APIs: `f2fs_invalidate_blocks()`, `f2fs_is_checkpointed_data()`, `f2fs_flush_sit_entries()`, `f2fs_dirty_to_prefree()`, `f2fs_get_unusable_blocks()`, and `f2fs_disable_cp_again()` maintain valid-block maps, checkpointed maps, dirty segment lists, and CP-disabled unusable-space accounting.
- Allocation/write APIs: `f2fs_allocate_data_block()`, `f2fs_allocate_new_section()`, `f2fs_allocate_pinning_section()`, `f2fs_allocate_new_segments()`, `f2fs_outplace_write_data()`, `f2fs_inplace_write_data()`, `f2fs_do_write_node_page()`, `f2fs_do_write_meta_page()`, `f2fs_replace_block()`, and `f2fs_do_replace_block()`.
- Summary/checkpoint APIs: `f2fs_npages_for_summary_flush()`, `f2fs_get_sum_folio()`, `f2fs_write_data_summaries()`, `f2fs_write_node_summaries()`, `f2fs_lookup_journal_in_cursum()`, and mount-time summary restoration helpers.
- Build/teardown APIs: `f2fs_build_segment_manager()`, `f2fs_destroy_segment_manager()`, `f2fs_create_segment_manager_caches()`, and `f2fs_destroy_segment_manager_caches()`.
- Key data structures used from `segment.h`: `struct sit_info`, `struct seg_entry`, `struct sec_entry`, `struct free_segmap_info`, `struct dirty_seglist_info`, `struct curseg_info`, `struct sit_entry_set`, `struct revoke_entry`, `struct discard_cmd_control`, `struct discard_cmd`, `struct discard_entry`, `struct flush_cmd_control`, and `struct victim_sel_policy`.

## Control Flow

Mount-time setup enters `f2fs_build_segment_manager()`. It allocates `f2fs_sm_info`, initializes flush/discard controls, builds SIT state, free segment maps, current segments, SIT entries, dirty segment maps, validates current segments, and initializes modification-time bounds for GC. Summary restoration is part of curseg construction: compacted or normal summary blocks are read from checkpoint metadata, journals are copied into curseg caches, and `reset_curseg()` reconstructs active logs.

The write path chooses a segment type with `__get_segment_type()` based on active log count, page type, inode temperature, GC state, age extent cache, and write hints. `do_write_page()` calls `f2fs_allocate_data_block()`, which locks `curseg_lock`, the target curseg mutex, and the SIT sentry lock; chooses `NEXT_FREE_BLKADDR`; waits for conflicting discard; updates summary entries; advances LFS or SSR offsets; updates segment mtimes and SIT maps for new and old blocks; rotates to a new segment or SSR victim if the segment is full; updates dirty segment state; and queues the `f2fs_io_info` into the merged write list. Out-of-place data and node writes wrap this flow, while in-place writes bypass segment allocation after validating that the old block belongs to a data segment.

SIT update flow centers on `update_sit_entry()`. Allocation sets bits in `cur_valid_map`, updates discard and checkpoint maps when allowed, increments valid counters, and marks the SIT entry dirty. Invalidation clears valid bits, accounts CP-disabled unusable checkpointed blocks, refreshes discard maps, decrements checkpoint counters where needed, and marks the segment dirty or prefree through `locate_dirty_segment()`. Checkpoint flushing collects dirty SIT entries into `sit_entry_set` groups, prefers the cold-data summary journal when space exists, otherwise writes next SIT pages, records discard candidates, clears dirty sentry bits, and finally converts prefree segments to free segments.

Discard flow queues ranges into an rb-tree and length-bucketed pending lists. `f2fs_clear_prefree_segments()` issues segment or section discards for prefree ranges and small block-unit discards collected from SIT deltas. The discard thread builds a `discard_policy` for background or forced operation, submits eligible `discard_cmd` objects, waits for completion, and adapts its sleep interval to issued work or IO-awareness delays. `f2fs_trim_fs()` checkpoints with `CP_DISCARD`, optionally issues fstrim commands synchronously, and reports trimmed bytes through the caller's `fstrim_range`.

Flush flow either submits `blkdev_issue_flush()` directly or batches concurrent flush requests through `issue_flush_thread()`. In FLUSH_MERGE mode, the first request may execute directly while later requests enqueue `flush_cmd` nodes, receive the same result, and complete through per-command completions.

Atomic write commit flow waits for dirty page writeback, takes the inode GC write semaphore and global operation lock, scans the COW inode's data blocks, validates each candidate, allocates revoke entries, replaces target inode blocks with COW blocks, clears COW mappings, and either marks the atomic commit complete or replays the revoke list on failure.

Zoned-device support adds zone reset submission, write-pointer validation, curseg write-pointer repair, usable-block calculation for sections with unusable tail capacity, and special pinned-section allocation behavior.

## Dependencies

- Internal F2FS headers: `f2fs.h`, `segment.h`, `node.h`, `gc.h`, and `iostat.h`.
- Kernel block and bio APIs: `blkdev_issue_flush()`, `__blkdev_issue_discard()`, `submit_bio()`, `bio_alloc()`, `blkdev_zone_mgmt()`, `blkdev_report_zones()`, `blkdev_issue_zeroout()`, and block-device discard capability helpers.
- Kernel concurrency primitives: mutexes, rw semaphores, spinlocks, completions, wait queues, llist, kthreads, freezer support, and folio writeback waits.
- Kernel containers and allocators: rb-trees, linked lists, slab caches, `f2fs_kzalloc()`, `f2fs_kvzalloc()`, `f2fs_kmem_cache_alloc()`, and `kvfree()`.
- F2FS subsystem APIs outside this file: node lookup and update, NAT/free-nid cache reclaim, GC victim selection and execution, checkpoint writing, extent cache lookup/update, merged write submission, inode flag handling, dirty inode sync, metadata folio helpers, error handling, statistics, tracepoints, and fault injection.

## Integration Points

- The checkpoint path calls `f2fs_flush_sit_entries()`, `f2fs_write_data_summaries()`, `f2fs_write_node_summaries()`, `f2fs_clear_prefree_segments()`, and flush/discard helpers to persist segment state.
- The writeback path uses `f2fs_outplace_write_data()`, `f2fs_do_write_node_page()`, `f2fs_do_write_meta_page()`, `f2fs_inplace_write_data()`, and allocation helpers to place blocks and submit bios.
- GC integrates through `f2fs_need_SSR()`, `get_ssr_segment()`, `get_atssr_segment()`, `f2fs_get_section_mtime()`, dirty/victim maps, ATGC curseg setup, and `f2fs_replace_block()`.
- Mount and unmount integrate through `f2fs_build_segment_manager()`, `f2fs_destroy_segment_manager()`, cache creation/destruction, summary restoration, SIT rebuild, free/dirty map initialization, discard timeout handling, and zoned write-pointer checks.
- Sysfs/mount-option behavior feeds into active log count, LFS mode, discard unit, realtime discard, FLUSH_MERGE, NOBARRIER, IPU policy, ATGC, fragment mode, allocation policy hints, and zoned allocation policy.
- Multi-device support is reflected in per-device flush state, dirty-device tracking, target device selection for writes/discards, and block-address translation.

## Risks

- Lock ordering is delicate: allocation and replacement paths combine `curseg_lock`, curseg mutexes, SIT `sentry_lock`, dirty segment mutexes, and discard locks. Changing order can deadlock writeback, checkpoint, GC, or discard.
- SIT bitmap correctness is central. Off-by-one errors in reversed bit scanning, section-capacity handling, or `ckpt_valid_map` updates can expose live blocks to SSR/discard or leak free space.
- CP-disabled accounting has special semantics for checkpointed blocks that cannot be reused; changes to invalidation or allocation may corrupt `unusable_block_count`.
- Discard command lifetime relies on `state`, `ref`, `bio_ref`, completions, rb-tree membership, and pending/wait list transitions. A missed reference or state transition can cause use-after-free, lost trim, or hangs on completion.
- Zoned devices have stricter alignment and write-pointer requirements. Misclassifying conventional versus sequential zones or section capacities can produce write failures or force filesystem errors.
- Atomic-write replacement must maintain the revoke list until success is certain. Allocation failure, invalid block detection, or timeout injection paths must leave target and COW mappings consistent.
- Summary restoration and flushing must match checkpoint flags and compacted/normal layouts; mismatches break mount recovery and GC's ability to interpret segments.

## Test and Build Signals

- Build coverage should include normal and `CONFIG_BLK_DEV_ZONED` configurations, plus `CONFIG_F2FS_CHECK_FS` to exercise mirror bitmap checks and extra assertions.
- Mount/recovery tests should cover compacted summaries, normal summaries, readonly images, CP error paths, and invalid SIT or current-segment metadata detection.
- Runtime tests should exercise buffered out-of-place writes, direct or in-place writes, node writes, GC migration, SSR fallback, ATGC, pinned sections, and resize allocation.
- Discard tests should cover realtime discard, block/segment/section discard units, fstrim with `minlen`, umount discard timeout, devices without discard support, and multi-device address splits.
- Zoned tests should verify zone reset alignment, curseg write-pointer repair, pinned section allocation in conventional zones, and sequential-zone capacity truncation.
- Atomic-write tests should cover successful commit, abort with clean truncation, replacement-mode truncation, revoke on injected failure, and COW inode valid-count accounting.
