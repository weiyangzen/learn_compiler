# Research: sources/linux/fs/jfs/jfs_discard.c

## Purpose
This file implements discard/TRIM support for JFS. It provides a low-level helper to issue discard for a block range and a FITRIM backend that trims free blocks across allocation groups.

## Important APIs/Data Structures
Exported functions are `jfs_issue_discard(struct inode *ip, u64 blkno, u64 nblocks)` and `jfs_ioc_trim(struct inode *ip, struct fstrim_range *range)`. `jfs_ioc_trim` uses `struct bmap` and the allocation map helper `dbDiscardAG`.

## Control Flow
`jfs_issue_discard` calls `sb_issue_discard` with `GFP_NOFS`, logs errors and debug information, and returns void. `jfs_ioc_trim` converts the user byte range to filesystem blocks, normalizes `minlen` to at least one block, takes `s_umount` read protection, validates the bmap and range, clamps the end to map size, converts start/end blocks to allocation group numbers, calls `dbDiscardAG` for each allocation group, drops `s_umount`, and reports trimmed bytes in `range->len`.

## Dependencies
The file depends on Linux block discard APIs, superblock locking, `struct fstrim_range`, JFS superblock/incore definitions, `jfs_dmap.h`, and debug macros.

## Integration Points
`ioctl.c` calls `jfs_ioc_trim` for FITRIM after capability and device-discard checks. `jfs_dmap.c` calls `jfs_issue_discard` for online discard in `dbFree` and for explicit trim ranges in `dbDiscardAG`.

## Risks
Range conversion truncates byte values to block units, so small or unaligned ranges can become invalid. `jfs_issue_discard` logs but does not propagate discard failure. `jfs_ioc_trim` relies on `dbDiscardAG` to temporarily allocate free ranges and free them again; failures there affect reported trim length.

## Test/Build Signals
Tests should cover FITRIM ranges below block size, minlen below one block, minlen larger than AG size, start beyond map size, end clamping, unsupported devices through ioctl, and discard error logging without filesystem corruption.
