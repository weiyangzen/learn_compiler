# Research: sources/linux/fs/nilfs2/ioctl.c

## Purpose
`ioctl.c` implements NILFS user-control operations for checkpoint/snapshot management, metadata queries, cleaner/GC segment movement, sync, resize, trim, allocation range control, file attributes, and filesystem labels.

## Important APIs/data structures
- `nilfs_ioctl()` and `nilfs_compat_ioctl()` dispatch ioctl commands.
- `nilfs_ioctl_wrap_copy()` pages user array requests through a one-page kernel buffer and updates `struct nilfs_argv`.
- File attributes are handled by `nilfs_fileattr_get()` and `nilfs_fileattr_set()`.
- Checkpoint, segment usage, DAT vinfo, and bdesc query callbacks feed `nilfs_ioctl_get_info()`.
- Cleaner helpers include `nilfs_ioctl_move_blocks()`, `nilfs_ioctl_prepare_clean_segments()`, and `nilfs_ioctl_clean_segments()`.
- Administrative helpers handle sync, resize, FITRIM, allocation range, and fs label get/set.

## Control flow
Dispatch validates command numbers, capabilities, and write access for mutating operations. Query ioctls copy an argv descriptor from userspace, validate item size, call `nilfs_ioctl_wrap_copy()`, and copy the updated descriptor back. Checkpoint mode and deletion start NILFS transactions around cpfile changes. Cleaner ioctl copies five user arrays, validates sizes/counts against segment bounds, serializes with `THE_NILFS_GC_RUNNING`, stages source blocks through GC inodes, optionally marks the filesystem discontinued, calls segment cleaning, then removes all GC inodes. Sync constructs and flushes a segment, optionally returning the new checkpoint number.

## Dependencies
The file depends on cpfile, sufile, DAT, bmap, segment construction/cleaning, GC inode helpers, mount write accounting, capability checks, usercopy/vmalloc helpers, discard APIs, and superblock label update functions.

## Integration points
Regular and directory file operations in `file.c`/`dir.c` route `.unlocked_ioctl` here. Cleaner daemons use the GC and metadata query commands. Administrative tools use checkpoint, resize, trim, allocation range, sync, and label commands.

## Risks
This is a broad userspace boundary: integer overflow checks, item-size checks, capability checks, and copy_to/from_user behavior are critical. The checked source text contains suspicious duplicated or extra statements, including a duplicated `return ret;` after `mnt_want_write_file()` and an extra closing brace in `nilfs_ioctl_move_blocks()`; these are high-priority build/review signals. Cleaner staging must always clear GC-running state and release kbufs/gcinodes on failure.

## Test/build signals
Build should catch syntax issues and compat ioctl prototype mismatches. Runtime coverage should include all ioctl commands, invalid sizes/counts, unprivileged failures, 32-bit compat dispatch, cleaner success/failure, interrupted sync, resize boundary checks, FITRIM unsupported devices, and label length validation.
