# Research: sources/linux/fs/btrfs/dev-replace.h

## Purpose
This header declares the Btrfs device replacement interface used by mount, ioctl, transaction, bio, scrub, and unmount paths. It hides the implementation while exposing lifecycle, status, cancellation, resume, block-group completion, and bio counter helpers.

## Important APIs and Data Structures
The header forward-declares ioctl args, filesystem info, transactions, device replace state, block groups, and devices. Key APIs are `btrfs_init_dev_replace()`, `btrfs_run_dev_replace()`, `btrfs_dev_replace_by_ioctl()`, `btrfs_dev_replace_status()`, `btrfs_dev_replace_cancel()`, `btrfs_dev_replace_suspend_for_unmount()`, `btrfs_resume_dev_replace_async()`, `btrfs_dev_replace_is_ongoing()`, `btrfs_finish_block_group_to_copy()`, `btrfs_bio_counter_inc_blocked()`, `btrfs_bio_counter_sub()`, and inline `btrfs_bio_counter_dec()`.

## Control Flow
Mount initializes replacement state, ioctl paths start or cancel replacement, commit paths persist state with `btrfs_run_dev_replace()`, unmount may suspend active replacement, and remount can resume it asynchronously. Bio paths increment the replace bio counter with blocking awareness so finishing/removal can wait for in-flight I/O.

## Dependencies
The interface depends on Linux basic types and compiler annotations plus Btrfs device, block group, transaction, and ioctl structures defined elsewhere.

## Integration Points
Volume mapping code uses `btrfs_dev_replace_is_ongoing()` and bio counters while duplicating writes. Scrub and zoned block-group code call `btrfs_finish_block_group_to_copy()`. Ioctl dispatchers use the start/status/cancel functions, and transaction commit uses the run helper to write the device replace item.

## Risks
Callers must respect the ongoing-state semantics: suspended replacement still counts as ongoing even if the target device is missing. Bio counter helpers can block when replacement finishing is removing devices, so they must be used only in contexts where waiting is valid. Status and ioctl arguments must match the kernel UAPI layout.

## Test and Build Signals
Build signals include unresolved references from ioctl, scrub, transaction, or volume code if prototypes drift. Runtime signals include correct ioctl results, safe unmount/resume behavior, and no I/O submitted to a removed replacement target.
