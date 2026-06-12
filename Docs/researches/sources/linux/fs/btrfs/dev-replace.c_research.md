# Research: sources/linux/fs/btrfs/dev-replace.c

## Purpose
This file implements Btrfs online device replacement. It persists replacement state, creates and validates the target device, duplicates new writes to source and target while scrub copies committed extents, handles resume/cancel/unmount transitions, and finishes by swapping the target into the filesystem in place of the source.

## Important APIs and Data Structures
Public APIs include `btrfs_init_dev_replace()`, `btrfs_run_dev_replace()`, `btrfs_dev_replace_by_ioctl()`, `btrfs_dev_replace_status()`, `btrfs_dev_replace_cancel()`, `btrfs_dev_replace_suspend_for_unmount()`, `btrfs_resume_dev_replace_async()`, `btrfs_dev_replace_is_ongoing()`, `btrfs_finish_block_group_to_copy()`, and bio counter helpers. The central state is `struct btrfs_dev_replace` inside `fs_info`, with `srcdev`, `tgtdev`, state enum, cursors, error counters, waitqueue, `rwsem`, and finish/cancel/unmount mutex.

## Control Flow
Mount-time initialization reads the `BTRFS_DEV_REPLACE_KEY` item from the device tree and reconstructs source/target device pointers for active replacements. Starting replacement validates source and target, commits current device sizes, adds the target as the special replace device, marks zoned block groups that must stay read-only while copied, switches the state to started, commits that state, then invokes scrub over the source device. Finishing flushes delalloc and ordered roots, commits until the source has no pending post-commit updates, locks device and chunk lists, optionally updates the mapping tree from source to target, swaps devids and UUIDs, removes the source, updates sysfs, scratches source superblocks, and commits the final state. Cancel and unmount paths either cancel active scrub or mark the operation suspended/canceled and persist cleanup.

## Dependencies
The implementation depends on block-device open and validation, Btrfs device and chunk mapping management, transaction commits, scrub, sysfs device registration, zoned block group handling, superblock writing/scratching, waitqueues, percpu bio counters, kthreads, and exclusive operation coordination.

## Integration Points
Io mapping code duplicates writes during active replacement. Scrub copies existing committed extents to the target. Transaction commit calls `btrfs_run_dev_replace()` to persist state changes. Mount/resume code calls the async resume helper when a replacement was interrupted. Device removal and mapping-tree code consume the final source/target swap state.

## Risks
Replacement must prevent races with new chunk allocation, write-all-super operations, in-flight bios, scrub cancellation, and unmount. Missing source or target devices during mount are allowed only in degraded scenarios and may require manual cancellation. Zoned filesystems need block groups marked `TO_COPY` until all relevant stripes are copied. The target must be at least as large as the source and have compatible zone type; otherwise replacement must abort before state changes become durable.

## Test and Build Signals
Build coverage requires Btrfs volumes, scrub, sysfs, transaction, and zoned support. Runtime signals include successful replace start/status/cancel/resume ioctls, correct progress reporting, no stale replace target after mount, successful write duplication during scrub, correct mapping-tree device substitution, stable behavior under scrub errors, and no bio counter waits hanging during finish or target removal.
