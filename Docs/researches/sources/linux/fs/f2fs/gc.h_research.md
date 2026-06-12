# Research: sources/linux/fs/f2fs/gc.h

## Purpose

`gc.h` defines F2FS garbage-collection tuning constants, GC thread state, small GC helper structures, and inline free-space/threshold helpers used by GC and space-balancing code. It centralizes default sleep intervals, zoned-device GC thresholds, age-threshold GC parameters, pinned-file limits, and free/invalid block heuristics.

## Important APIs and Data Structures

- `struct f2fs_gc_kthread` stores the GC task, wait queues, sleep timing knobs, wake state, foreground-GC merge wait queue, and zoned-device boost/no-GC parameters.
- `struct gc_inode_list` provides a list plus radix tree for temporary inode tracking during GC.
- `struct victim_entry` stores an RB-tree/list node, section modification time, and segment number for age-threshold GC candidate ordering.
- Constants such as `DEF_GC_THREAD_*`, `LIMIT_INVALID_BLOCK`, `LIMIT_FREE_BLOCK`, `LIMIT_NO_ZONED_GC`, `LIMIT_BOOST_ZONED_GC`, `BOOST_GC_MULTIPLE`, `DEF_GC_FAILED_PINNED_FILES`, and `DEF_MAX_VICTIM_SEARCH` tune GC behavior.
- Inline helpers include `free_segs_blk_count_zoned`, `free_segs_blk_count`, `free_user_blocks`, `limit_invalid_user_blocks`, `limit_free_user_blocks`, `increase_sleep_time`, `decrease_sleep_time`, `has_enough_free_blocks`, `has_enough_invalid_blocks`, and `need_to_boost_gc`.

## Control Flow

- Free-block accounting starts with `free_segs_blk_count`; zoned devices route to `free_segs_blk_count_zoned`, which iterates free segments and sums `f2fs_usable_blks_in_seg` so zone capacity smaller than zone size is handled.
- `free_user_blocks` subtracts overprovisioned blocks from free segment blocks and clamps underflow to zero.
- Background GC boost decisions use `need_to_boost_gc`: zoned devices compare free sections against `boost_zoned_gc_percent`; non-zoned devices use invalid-block pressure from `has_enough_invalid_blocks`.
- `has_enough_invalid_blocks` checks both that invalid blocks exceed a percentage of total user space and that free user blocks are low relative to reclaimable invalid blocks.
- Sleep-time helpers move the background GC wait interval between min/max/no-GC intervals, with special handling when leaving no-GC sleep.

## Dependencies

- This header assumes F2FS core types and macros are available from includers, including `struct f2fs_sb_info`, `block_t`, `FREE_I`, `MAIN_SEGS`, `SEGS_TO_BLKS`, `free_segments`, `overprovision_segments`, `written_block_count`, and zoned feature helpers.
- It relies on Linux kernel primitives such as `task_struct`, wait queues, spinlocks, RB-tree nodes, lists, and bit operations.

## Integration Points

- `gc.c` consumes the thread struct, victim entries, inode list, tuning constants, and boost/free-space helpers.
- Mount/build paths initialize the fields in `struct f2fs_gc_kthread` and age-threshold management based on these defaults.
- Space-balancing and background GC policy use `need_to_boost_gc`, `has_enough_free_blocks`, and `has_enough_invalid_blocks` to decide when to run GC more aggressively.
- Zoned-device support depends on `free_segs_blk_count_zoned` to avoid overestimating usable free space in segments that span zone-capacity boundaries.

## Risks

- Threshold constants directly influence write amplification and latency; small changes can make GC too aggressive or too passive.
- Incorrect zoned free-space calculation can cause false ENOSPC avoidance or unexpected ENOSPC by counting unusable blocks.
- `free_user_blocks` depends on overprovision accounting; bad assumptions can make boost decisions unstable near low-space conditions.
- Sleep-time updates are simple but affect background GC duty cycle and foreground pressure.

## Test and Build Signals

- Build signals should cover normal and zoned F2FS builds because zoned helpers compile different behavior into free-space calculations.
- Runtime signals include background GC sleep interval changes, GC boost activation, no-GC sleep on zoned devices, and free/invalid block threshold transitions.
- Low-space tests should compare non-zoned invalid-block-triggered boost with zoned free-section-triggered boost.
- Zoned tests should include zone-capacity values not aligned to F2FS segment size to exercise `free_segs_blk_count_zoned`.
