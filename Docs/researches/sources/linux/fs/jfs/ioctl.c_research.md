# Research: sources/linux/fs/jfs/ioctl.c

## Purpose
This file implements JFS file attribute get/set support and the JFS ioctl entry point, currently handling FITRIM. It translates between JFS on-disk mode2 flags and generic Linux file attribute flags.

## Important APIs/Data Structures
Important functions are `jfs_fileattr_get`, `jfs_fileattr_set`, and `jfs_ioctl`. The static `jfs_map` table maps JFS flags such as `JFS_NOATIME_FL`, `JFS_APPEND_FL`, and `JFS_IMMUTABLE_FL` to generic `FS_*` flags. `jfs_map_ext2` performs bidirectional translation.

## Control Flow
`jfs_fileattr_get` rejects special dentries, masks user-visible JFS flags from `mode2`, maps them to generic flags, and fills `file_kattr`. `jfs_fileattr_set` rejects special dentries and fsxattr-style requests, maps incoming flags to JFS bits, strips dirsync for non-directories, denies quota files, preserves non-user-modifiable bits, updates inode flags/ctime, and marks the inode dirty. `jfs_ioctl` switches on the command; for `FITRIM`, it requires `CAP_SYS_ADMIN`, verifies discard support, copies a `fstrim_range` from user space, raises `minlen` to device discard granularity, calls `jfs_ioc_trim`, and copies the updated range back.

## Dependencies
The file depends on Linux capability, blkdev discard, fileattr, user-copy, and VFS headers. JFS dependencies include `jfs_dinode.h` for flag values, `jfs_inode.h` for inode flag propagation, `jfs_dmap.h`, and `jfs_discard.h`.

## Integration Points
`file.c` installs `jfs_fileattr_get`, `jfs_fileattr_set`, and `jfs_ioctl` in regular-file operations. FITRIM integrates with `jfs_discard.c`, which calls `dbDiscardAG` in the allocation map.

## Risks
Flag translation must preserve unknown/non-user-modifiable `mode2` bits. FITRIM performs user copies and capability checks; incorrect range conversion or discard-granularity handling could over-trim or misreport trimmed length. Special files and quota files intentionally reject attribute mutation.

## Test/Build Signals
Tests should cover fileattr get/set for regular files and directories, dirsync stripping on non-directories, immutable/append flag propagation, quota-file rejection, special-file `-ENOTTY`, unsupported fsxattr requests, FITRIM permission denial, discard-unsupported devices, invalid user pointers, and successful trim length reporting.
