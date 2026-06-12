# Research: sources/linux/fs/f2fs/segment.h

## Purpose

`segment.h` defines the F2FS segment-manager contract used by `segment.c`, GC, checkpoint, node, and writeback code. It provides address translation macros, segment/section/zone classification helpers, core metadata structures for SIT/free/dirty/current segment state, allocation and GC policy constants, and inline routines for fast validity, checkpoint, free-space, summary, and discard-thread operations.

## Important APIs and Data Structures

- Address and geometry macros: `MAIN_BLKADDR()`, `SEG0_BLKADDR()`, `MAIN_SEGS()`, `MAIN_SECS()`, `TOTAL_SEGS()`, `MAX_BLKADDR()`, `START_BLOCK()`, `NEXT_FREE_BLKADDR()`, `GET_SEGNO()`, `GET_SEC_FROM_SEG()`, `GET_SEG_FROM_SEC()`, `GET_ZONE_FROM_SEG()`, `CAP_BLKS_PER_SEC()`, `GET_SUM_BLOCK()`, and `SUM_BLK_PAGE_ADDR()`.
- Allocation and GC policy enums: `LFS`, `SSR`, `AT_SSR`; `GC_CB`, `GC_GREEDY`, `GC_AT`, `ALLOC_NEXT`, `FLUSH_DEVICE`; and `BG_GC`/`FG_GC`.
- `struct victim_sel_policy` describes a GC/SSR victim search: allocation mode, GC mode, dirty bitmap, scan bounds, cost, selected segment, age values, and one-time GC status.
- `struct seg_entry` is the cached SIT entry for one segment: segment type, valid block count, checkpoint valid count, current and checkpoint valid maps, optional mirror map, discard map, and modification time.
- `struct sec_entry` caches section-level valid and checkpoint-valid block totals for large-section filesystems.
- `struct sit_info` owns SIT cache state: SIT addresses, dirty sentry bitmap, segment and section entries, SIT bitmap and mirror, temporary bitmap, sentry lock, modification-time ranges, and last victims.
- `struct free_segmap_info` tracks free segment and section bitmaps plus counts under `segmap_lock`.
- `enum dirty_type` and `struct dirty_seglist_info` define dirty segment classifications, section-level dirty/victim/pinned maps, and the segment-list mutex.
- `struct curseg_info` captures one active log: summary block, journal, allocation type, segment type, current segment, next block offset, zone, preallocated next segment, fragmentation state, and initialization status.
- `struct sit_entry_set` groups dirty SIT entries by SIT block for checkpoint flushing.
- Inline helpers provide accessors and checks: `CURSEG_I()`, `is_curseg()`, `is_cursec()`, `get_seg_entry()`, `get_sec_entry()`, `get_valid_blocks()`, `get_ckpt_valid_blocks()`, `sanity_check_valid_blocks()`, `check_block_count()`, `current_sit_addr()`, `next_sit_addr()`, `get_mtime()`, `set_summary()`, `wake_up_discard_thread()`, and writeback sizing helpers.

## Control Flow

The header's macros translate between logical main-area segment numbers and physical block addresses. `GET_SEGNO()` turns a valid block address into a relative main-area segment, while `START_BLOCK()` and `NEXT_FREE_BLKADDR()` map segment and curseg state back to block addresses. Section and zone helpers layer on top of segment numbers so allocation, discard, and GC code can operate at segment, section, or zone granularity.

SIT data flows through `seg_info_from_raw_sit()`, `__seg_info_to_raw_sit()`, `seg_info_to_sit_folio()`, and `seg_info_to_raw_sit()`. On read, raw little-endian SIT entries populate cached valid counts, maps, type, and mtime. On checkpoint, cached entries are written back to journal or SIT pages, and checkpoint-valid maps/counts are synchronized with current valid state.

Free-space state flows through `__set_free()`, `__set_inuse()`, `__set_test_and_free()`, and `__set_test_and_inuse()`. These helpers update segment and section bitmaps consistently, maintain counts, and clear stale next-victim hints when a section becomes free. The section helpers account for current sections and large-section capacity.

Checkpoint readiness and allocation pressure use `free_sections()`, `reserved_sections()`, `prefree_segments()`, `dirty_segments()`, `__get_secs_required()`, `has_not_enough_free_secs()`, `has_enough_free_secs()`, `has_enough_free_blks()`, `f2fs_is_checkpoint_ready()`, `excess_prefree_segs()`, and `utilization()`. Dirty node, dentry, metadata, and LFS data pages are translated into section requirements after subtracting space left in current logs.

SIT consistency checks use `check_block_count()` to compare raw SIT valid-bit maps against raw valid-block counts and usable per-segment capacity. `current_sit_addr()`, `next_sit_addr()`, and `set_to_next_sit()` implement the double-buffered SIT layout selected by the SIT bitmap.

Discard wakeups are mediated by `wake_up_discard_thread()`, which scans pending discard buckets above the configured granularity, checks IO idleness unless forced, marks `discard_wake`, and wakes the discard wait queue.

## Dependencies

- Kernel block and writeback headers: `<linux/blkdev.h>` and `<linux/backing-dev.h>`.
- F2FS core types and constants supplied by included users: `struct f2fs_sb_info`, `struct f2fs_sm_info`, `struct f2fs_sit_entry`, `struct f2fs_summary`, `struct f2fs_summary_block`, `struct f2fs_journal`, checkpoint flags, dirty page counters, segment type constants, and page/temp types.
- Kernel primitives: bit operations, spinlocks, mutexes, rw semaphores, lists, folios, endian conversion, and writeback control.
- Functions implemented elsewhere in F2FS: `f2fs_usable_blks_in_seg()`, `valid_user_blocks()`, `valid_node_count()`, `get_available_block_count()`, `get_pages()`, `f2fs_time` helpers, error handling, discard idleness checks, and block-address verification.

## Integration Points

- `segment.c` uses nearly every structure and inline helper here for allocation, SIT updates, dirty/free map management, discard scheduling, checkpoint summary handling, and segment-manager build/teardown.
- GC code consumes `victim_sel_policy`, dirty/victim maps, `get_valid_blocks()`, section mtime helpers from `segment.c`, and segment/section translation macros.
- Checkpoint code consumes SIT bitmap helpers, summary address helpers, dirty SIT structures, `get_sit_bitmap()`, and free-space readiness helpers.
- Writeback code uses `nr_pages_to_skip()`, `nr_pages_to_write()`, address verification, summary construction, and curseg accessors.
- Zoned-device support depends on capacity macros and section/zone translation helpers to distinguish fully usable and partially usable sections.

## Risks

- Many macros evaluate arguments directly and assume initialized `SM_I(sbi)` or valid raw superblock fallback. Passing expressions with side effects or using helpers before mount initialization can miscompute addresses.
- Free bitmaps use set bits for in-use segments after initialization, while helper names describe transitions. Misunderstanding the polarity can invert free-space accounting.
- Large-section handling requires section-level counters to stay synchronized with per-segment entries. Missing `set_ckpt_valid_blocks()` or `sanity_check_valid_blocks()` around SIT changes can corrupt GC and SSR decisions.
- `check_block_count()` enforces usable capacity for zoned segments. Incorrect capacity helpers can mark valid tail bits as corruption or allow writes beyond zone capacity.
- Inline helpers hide locking assumptions. For example, SIT entry readers/writers generally require `sentry_lock`, and free map mutations require `segmap_lock`; callers must already be in the correct segment-manager critical section.
- The discard wake helper assumes `SM_I(sbi)->dcc_info` is initialized and pending lists are stable under `cmd_lock`.

## Test and Build Signals

- Compile configurations should include regular block devices, `CONFIG_BLK_DEV_ZONED`, and `CONFIG_F2FS_CHECK_FS` to validate alternate capacity and mirror-bitmap paths.
- Unit-style assertions are mostly runtime `f2fs_bug_on()` and corruption handlers; useful test signals include mount success, fsck-clean state, and absence of `ERROR_INCONSISTENT_SIT`, `ERROR_INVALID_CURSEG`, and bitmap mismatch logs.
- Workloads should exercise 2, 4, and 6 active logs; large sections; CP-disabled mode; LFS and SSR; discard unit variations; and fragmented allocation mode because header helpers gate many of those behaviors.
- Checkpoint tests should verify SIT bitmap toggling, current versus next SIT page addresses, summary block address calculations, dirty SIT grouping, and checkpoint-ready free-section calculations.
