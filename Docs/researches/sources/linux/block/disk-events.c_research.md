# Research: sources/linux/block/disk-events.c

## Purpose
`disk-events.c` implements generic polling and reporting for disk events such as media change and eject request. It provides per-disk event state, delayed polling work, event blocking/unblocking during sensitive operations, uevent delivery, and sysfs controls for polling intervals.

## Important APIs/data structures
- `struct disk_events`: per-disk event engine containing:
  - list membership in the global `disk_events` list
  - target `gendisk`
  - spinlock plus `block_mutex`
  - block depth counter
  - pending and clearing event bitmasks
  - polling interval override `poll_msecs`
  - delayed work item `dwork`
- Main APIs:
  - `disk_block_events()`
  - `disk_unblock_events()`
  - `disk_flush_events()`
  - `disk_check_media_change()`
  - `disk_force_media_change()`
  - lifecycle helpers `disk_alloc_events()`, `disk_add_events()`, `disk_del_events()`, `disk_release_events()`
- Sysfs attributes:
  - `events`
  - `events_async`
  - `events_poll_msecs`
- Global tuning:
  - module parameter `block.events_dfl_poll_msecs`

## Control flow
- Allocation/setup:
  - `disk_alloc_events()` allocates and initializes `struct disk_events` only for disks that advertise `fops->check_events` and a non-zero `disk->events`.
  - `disk_add_events()` links the object into the global list and performs the initial unblock so polling can start.
- Blocking/unblocking:
  - `disk_block_events()` increments the block depth and, for the outermost blocker, synchronously cancels delayed work.
  - `disk_unblock_events()` decrements the depth and, when it reaches zero, queues immediate or delayed polling depending on the selected interval.
- Polling/check path:
  - `disk_events_workfn()` calls `disk_check_events()`.
  - `disk_check_events()` calls the disk driver’s `check_events()` callback with the current clearing mask, merges newly observed bits into `ev->pending`, requeues polling if needed, increments disk sequence on media change, and optionally sends userspace uevents.
- Synchronous clear path:
  - `disk_clear_events()` blocks polling, snapshots pending-clearing state safely, invokes `disk_check_events()`, restarts work if a concurrent flush requested more clearing, and finally returns and clears matching pending bits.
  - `disk_check_media_change()` is a specialized wrapper over `disk_clear_events()` that also marks the disk for partition rescan on media change.
- Explicit event injection:
  - `disk_force_media_change()` sends a media-change uevent, bumps disk sequence, and marks the whole-disk bdev dead so caches/inodes are invalidated.
- Sysfs/runtime tuning:
  - `disk_events_poll_msecs_store()` blocks events, updates the disk-specific interval, and unblocks with immediate recheck.
  - Changing the module parameter triggers `disk_events_set_dfl_poll_msecs()`, which walks all disks and flushes events to apply the new default.

## Dependencies
- Driver callback `disk->fops->check_events()`.
- Block core disk sequence tracking and dead-bdev invalidation (`inc_diskseq()`, `bdev_mark_dead()`).
- Delayed work on `system_freezable_power_efficient_wq`.
- Sysfs device attributes and module parameter infrastructure.

## Integration points
- Generic disk lifecycle code calls `disk_alloc_events()`, `disk_add_events()`, `disk_del_events()`, and `disk_release_events()`.
- User-visible integration exists through sysfs files under `/sys/block/<disk>/`.
- Event consumers include partition rescan logic via `GD_NEED_PART_SCAN` and userspace uevents when `DISK_EVENT_FLAG_UEVENT` is set.
- Event flushing is designed to be coordinated with operations holding `disk->open_mutex`.

## Risks
- The block-depth and delayed-work interactions are subtle. The code intentionally allows `disk_clear_events()` to ignore the normal block count for synchronous fetching, so callers need to understand that “blocked” does not mean “no checks anywhere.”
- Driver `check_events()` callbacks run under this machinery; slow or misbehaving implementations affect both polling and synchronous clear paths.
- The race handling around `ev->clearing` is careful but nontrivial. Concurrent `disk_flush_events()` while `disk_clear_events()` is running is explicitly handled, and regressions here would lose clears or starve polling.

## Test/build signals
- Exported symbols:
  - `disk_check_media_change`
  - `disk_force_media_change`
- Visible sysfs attributes:
  - `events`
  - `events_async`
  - `events_poll_msecs`
- Module parameter: `block.events_dfl_poll_msecs`.
- Warning/test signal: `WARN_ON_ONCE()` checks invalid unblock/release states and uncleared masks.
