# Research: sources/linux/fs/f2fs/gc.c

## Purpose

`gc.c` implements F2FS garbage collection, victim selection, background GC thread management, age-threshold GC, pinned-section handling, migration of valid node and data blocks, explicit GC range movement, GC cache lifecycle, GC manager initialization, and filesystem resize shrink support. It is responsible for reclaiming dirty segments while respecting log-structured allocation, checkpoint state, zoned-device constraints, pinned files, and foreground space pressure.

## Important APIs and Data Structures

- `f2fs_start_gc_thread` and `f2fs_stop_gc_thread` create and stop the per-filesystem background GC kthread stored in `struct f2fs_gc_kthread`.
- `f2fs_get_victim` selects victim segments for GC or SSR using `struct victim_sel_policy`, dirty segment bitmaps, segment age, valid block counts, and policy state in SIT.
- `f2fs_gc` is the main GC entry point. It consumes `struct f2fs_gc_control` and performs victim lookup, segment migration, checkpoint decisions, pinned-section handling, and cleanup of temporary GC inode references.
- `do_garbage_collect`, `gc_node_segment`, and `gc_data_segment` move valid blocks out of victim segments using summary blocks, NAT lookups, node folios, data folios, and metadata-mapping paths.
- `struct gc_inode_list` deduplicates inodes loaded during data GC using a radix tree plus list so referenced inodes can be released after GC.
- `struct victim_entry` and the `victim_entry_slab` support age-threshold GC and age-threshold SSR through an RB tree ordered by section mtime.
- `f2fs_gc_range` and `f2fs_resize_fs` expose targeted GC and shrink-resize behavior.

## Control Flow

- The background thread sleeps on its GC wait queue, foreground GC merge queue, or explicit wake flag. It skips readonly, frozen, checkpoint-error, and non-idle states, adjusts sleep intervals, chooses BG or FG style based on urgency/boost/merge state, fills `f2fs_gc_control`, calls `f2fs_gc`, wakes foreground waiters, and runs background metadata balancing.
- Victim selection begins by choosing a policy. BG GC normally uses cost-benefit or age-threshold mode; FG GC uses greedy; urgent and idle modes override this. SSR modes search dirty segments by segment, while LFS GC searches by section. Search bounds are capped for background GC except urgent and age-based cases.
- `f2fs_get_victim` handles caller-specified victims, cached next victims for large sections, BG-selected victim sections, checkpoint-disabled restrictions, pinned sections, current-section exclusion, and cost minimization. Age-threshold modes first collect candidates into an RB tree, then select by age/free-space score.
- `f2fs_gc` escalates to foreground GC when free sections are insufficient, writes checkpoints to reclaim prefree segments when useful, rejects background GC in critical paths, obtains victims, calls `do_garbage_collect`, loops until enough sections are free or requested sections are reclaimed, and resets victim state on exit.
- `do_garbage_collect` loads summary pages for the target section/window, validates summary type against SIT segment type, skips current log sections, and dispatches node or data migration. For large sections and zoned devices, it limits the migration window and tracks the next victim segment.
- Node GC runs three phases over valid summary entries: NAT readahead, node-page readahead, then node folio load and `f2fs_move_node_folio` after confirming NAT block address still matches the victim block.
- Data GC runs five phases: NAT readahead, node readahead, inode readahead, data/page readahead and inode collection, then actual movement through either `move_data_page` or `move_data_block`. It validates liveness by comparing summary info, node version, inode nid, node offset, and source block address.
- `move_data_page` rewrites data through normal data folios for ordinary files. `move_data_block` uses `META_MAPPING` to move blocks directly while preserving encrypted/meta handling and updating data block addresses.
- Resize shrink uses `f2fs_resize_fs`: preflight space and alignment checks, dry-run movement of segments outside the new main area, freeze, GC and checkpoint locking, actual movement, superblock and checkpoint metadata updates, checkpoint commit, and recovery/FSCK marking on failure.

## Dependencies

- Internal F2FS headers: `f2fs.h`, `node.h`, `segment.h`, `gc.h`, and `iostat.h`.
- F2FS subsystems used heavily: SIT dirty/free segment maps, summary blocks, NAT node info, checkpointing, current segment allocation, extent and block validity helpers, inode lookup, folio writeback, merged write submission, pin-file control, and resize metadata.
- Kernel primitives: kthreads, wait queues, freezer integration, slab caches, radix trees, RB trees, folios/page cache, block plugs, random offsets, read/write semaphores, spinlocks, and tracepoints.

## Integration Points

- File ioctl paths call `f2fs_gc`, `f2fs_gc_range`, and `f2fs_resize_fs` through `file.c`.
- Space-balancing paths call into GC when free sections fall below thresholds; with `GC_MERGE`, foreground callers can wait on the GC thread's foreground queue.
- Segment allocation uses `f2fs_get_victim` for SSR target selection as well as GC source selection.
- Pinned-file behavior integrates with `f2fs_pin_file_control` and pinned section maps to avoid repeatedly migrating data that cannot be moved.
- Checkpointing is both a dependency and an outcome: GC may write checkpoints to reclaim prefree segments, and resize relies on checkpoint barriers for durable metadata changes.
- Zoned-device behavior changes free-block accounting, background migration granularity, GC sleep defaults, no-GC thresholds, and boost behavior.

## Risks

- Victim selection must not choose current log sections, sections in use, sections pinned by previous failures, or sections with checkpointed data when checkpointing is disabled.
- The liveness checks in node and data GC are race-sensitive; moving a block after its node/NAT mapping changed would corrupt file data.
- Lock ordering is complex around summary folios, SIT sentry locks, inode `i_gc_rwsem`, page locks, GC locks, checkpoint locks, and freeze protection.
- Background GC must back off under write pressure; overly aggressive migration can amplify writes and starve foreground work.
- Pinned files can cause repeated GC skips; the threshold and pinned-section map avoid tight loops but must be reset correctly.
- Age-threshold GC relies on section mtime ranges; clock changes and dirty mtime initialization can skew candidate scoring.
- Resize failures after metadata changes require careful rollback and `SBI_NEED_FSCK` signaling.

## Test and Build Signals

- Build coverage should include normal, zoned, multi-device, checkpoint-disabled, compression, and `CONFIG_F2FS_CHECK_FS` configurations.
- Runtime GC tests should cover BG GC idle behavior, urgent modes, GC merge foreground waits, one-time zoned GC, greedy/cost-benefit/age-threshold policies, SSR victim selection, and pinned-file skip behavior.
- Data-integrity tests should verify node and data migration under concurrent writes, direct I/O, mmap writes, atomic/COW files, encrypted files, and meta-inode GC paths.
- Resize tests should cover aligned shrink, insufficient-space rejection, multi-device last-device constraints, dry-run movement, freeze/read-only handling, checkpoint-disabled rejection, and rollback on injected failures.
- Tracepoints `trace_f2fs_gc_begin`, `trace_f2fs_gc_end`, `trace_f2fs_get_victim`, and background GC traces provide key validation signals, along with GC/stat counters and skipped-rwsem counters.
