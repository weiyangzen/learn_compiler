# Research: sources/linux/fs/btrfs/discard.c

## Purpose
`discard.c` implements Btrfs asynchronous discard for data-only block groups. It queues block groups on ordered discard lists, rate-limits trim work, performs extent and bitmap discard passes, and moves fully trimmed empty block groups back to the unused block-group path.

## Important APIs/Data Structures
- `struct btrfs_discard_ctl`: global discard controller embedded in `btrfs_fs_info`; owns `discard_list[]`, delayed `work`, rate limits, counters, current `block_group`, and a spinlock.
- `struct btrfs_block_group`: carries discard state through `discard_index`, `discard_state`, `discard_cursor`, `discard_eligible_time`, and `discard_list`.
- Public entry points are `btrfs_discard_check_filter()`, `btrfs_discard_cancel_work()`, `btrfs_discard_queue_work()`, `btrfs_discard_schedule_work()`, `btrfs_discard_calc_delay()`, `btrfs_discard_update_discardable()`, `btrfs_discard_punt_unused_bgs_list()`, `btrfs_discard_resume()`, `btrfs_discard_stop()`, `btrfs_discard_init()`, and `btrfs_discard_cleanup()`.
- Filter constants include `BTRFS_DISCARD_INDEX_UNUSED`, `BTRFS_NR_DISCARD_LISTS`, `BTRFS_ASYNC_DISCARD_MAX_FILTER`, and `BTRFS_ASYNC_DISCARD_MIN_FILTER`.

## Control Flow
Initialization sets list heads, delayed work, counters, defaults for max discard size, IOPS, KB/s, and delay. `btrfs_discard_resume()` punts already unused block groups into discard queues and sets `BTRFS_FS_DISCARD_RUNNING`; `btrfs_discard_stop()` clears that bit.

Queueing flows through `btrfs_discard_queue_work()`: empty block groups enter the special unused list with a shorter delay, while non-empty data-only groups enter the active discard lists. `find_next_block_group()` chooses the earliest eligible head among lists, and `peek_discard_list()` claims a reference, initializes the cursor/state, and handles empty remapped block groups specially.

`btrfs_discard_workfn()` runs one trim slice per delayed-work invocation. It checks whether discard is still allowed, waits until eligibility time, picks the min length for the current list, then calls either `btrfs_trim_block_group_extents()`, `btrfs_trim_block_group_bitmaps()`, or `btrfs_trim_fully_remapped_block_group()`. Completed extent passes advance to bitmap passes; completed bitmap or remapped passes either mark a fully trimmed empty group unused or advance the filter index.

Scheduling uses `__btrfs_discard_schedule_work()` to combine base delay, byte-rate delay from the previous trim, block-group eligibility delay, and override adjustment. `btrfs_discard_calc_delay()` recalculates the base delay from discardable extent counts and IOPS limit.

## Dependencies
- Linux core facilities: delayed workqueues, `ktime_get_ns()`, `list_head`, atomics, spinlocks, jiffies conversion, and rate calculations.
- Btrfs helpers from included headers: block-group lifetime and state helpers, free-space-cache trim helpers, mount options, filesystem flags, and messages/assertions.
- The implementation depends on free-space-cache discard accounting and on block-group data-only classification; mixed block groups are explicitly excluded by queue insertion.

## Integration Points
- Called from free-space cache and block-group code when free regions become discardable, when block groups become unused, and when async discard is enabled or disabled.
- Uses transaction-commit accounting through `btrfs_discard_calc_delay()` and `btrfs_discard_update_discardable()`.
- Shutdown and remount paths call `btrfs_discard_cleanup()` or `btrfs_discard_stop()` to cancel work and purge queued groups.
- Connects to unused block-group deletion through `btrfs_mark_bg_unused()` after an empty group becomes fully trimmed.

## Risks
- Incorrect list/reference handling can leak or prematurely free block groups because queue entries hold block-group references.
- Races with discard disable, readonly transitions, transaction abort, or active work require careful use of `discard_ctl->lock` and delayed-work cancellation.
- Filter and bitmap state trade precision for coalescing, so overtrimming is possible by design.
- Full-remap and empty-block-group logic has special cases; mishandling `discard_index == BTRFS_DISCARD_INDEX_UNUSED` could loop or skip cleanup.

## Test/Build Signals
- Build coverage requires `discard.h` declarations to match the implementation and all trim helper calls to resolve.
- Runtime signals include discard byte counters, discardable extent/byte atomics, delayed-work scheduling, and block groups leaving the discard lists.
- Useful targeted tests would exercise async discard enable/disable, empty block group trimming, remapped empty groups, rate-limit changes, and cancellation while work is active.
