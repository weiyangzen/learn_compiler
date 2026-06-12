# Research: sources/linux/fs/btrfs/discard.h

## Purpose
`discard.h` exposes the async discard interface used by Btrfs block-group, free-space, mount, transaction, and teardown paths. It defines discard size thresholds and declares queue, scheduling, accounting, lifecycle, and cleanup functions implemented in `discard.c`.

## Important APIs/Data Structures
- Forward declarations: `struct btrfs_fs_info`, `struct btrfs_discard_ctl`, and `struct btrfs_block_group`.
- Size limits: `BTRFS_ASYNC_DISCARD_DEFAULT_MAX_SIZE`, `BTRFS_ASYNC_DISCARD_MAX_FILTER`, and `BTRFS_ASYNC_DISCARD_MIN_FILTER`.
- Public list/update functions: `btrfs_discard_check_filter()` and `btrfs_discard_update_discardable()`.
- Public work functions: `btrfs_discard_cancel_work()`, `btrfs_discard_queue_work()`, and `btrfs_discard_schedule_work()`.
- Lifecycle functions: `btrfs_discard_punt_unused_bgs_list()`, `btrfs_discard_resume()`, `btrfs_discard_stop()`, `btrfs_discard_init()`, and `btrfs_discard_cleanup()`.

## Control Flow
This header does not implement control flow, but it defines the call surface. Users initialize discard state with `btrfs_discard_init()`, queue or update block groups through the queue/accounting APIs while the filesystem runs, schedule work as needed, and stop/cleanup discard during remount or unmount.

## Dependencies
- Uses Linux type and size definitions from `<linux/types.h>` and `<linux/sizes.h>`.
- Depends on Btrfs-owned definitions for the opaque structs; callers must include the concrete headers when they need field access.

## Integration Points
- `disk-io.c` initializes and tears down discard state during filesystem lifecycle.
- Block-group and free-space code call the queue, filter, and accounting APIs as free space changes.
- Transaction/commit logic can recalculate scheduling delay through `btrfs_discard_calc_delay()`.

## Risks
- Constants in this header control discard batching behavior across the filesystem; changing them alters latency and device trim pressure.
- The API assumes callers pass valid block groups and controllers with appropriate lifetime rules; misuse can race with delayed work.
- Forward declarations keep compile dependencies light but hide ownership details, so call sites must follow the locking/reference contract from the implementation.

## Test/Build Signals
- Compile failures here usually indicate declaration drift from `discard.c` or missing struct declarations at call sites.
- Functional signals include async-discard mount option behavior, discard scheduling after frees, cleanup on unmount, and no leaked block-group references.
