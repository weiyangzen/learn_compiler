# Research: sources/linux/include/uapi/linux/fs.h

## Purpose
This header is a broad generic filesystem and block-device UAPI surface. It defines common file constants, clone/dedupe/trim structs, inode and extended attribute flags, block ioctls, generic filesystem ioctls, read/write flags, pagemap/procmap ioctl structs, and generic shutdown modes.

## Important APIs/Data Structures
Key structs include `file_clone_range`, `fstrim_range`, `fsuuid2`, `fs_sysfs_path`, `logical_block_metadata_cap`, `file_dedupe_range_info`, `file_dedupe_range`, `files_stat_struct`, `inodes_stat_t`, `fsxattr`, `file_attr`, `page_region`, `pm_scan_arg`, and `procmap_query`. Important ioctls include block ioctls `BLK*`, `FIFREEZE`, `FITHAW`, `FITRIM`, `FICLONE`, `FICLONERANGE`, `FIDEDUPERANGE`, `FS_IOC_GETFLAGS`, `FS_IOC_SETFLAGS`, `FS_IOC_FIEMAP`, label/UUID/sysfs path queries, logical block metadata capabilities, pagemap/procmap queries, and `FS_IOC_SHUTDOWN`.

## Control Flow
Userspace passes the exported constants or structs to syscalls/ioctls. The VFS, block layer, procfs, pagemap, or filesystem-specific handlers validate command numbers, copy structures, execute operations, and fill output fields.

## Dependencies
It includes `linux/limits.h`, `linux/ioctl.h`, `linux/types.h`, `linux/fscrypt.h` for userspace, and `linux/mount.h` outside the kernel.

## Integration Points
It integrates with almost every filesystem, block devices, FIEMAP, fscrypt, stat/proc tooling, page-tracking tools, clone/dedupe users, backup tools, and filesystem administration utilities.

## Risks
This is a central ABI header with many historical constants. Inode flag space is nearly exhausted and overlaps on-disk ext-family encodings. Several ioctls use variable-size arrays or userspace addresses, making size and compat validation essential.

## Test/Build Signals
Signals include broad UAPI header builds, xfstests for generic ioctls, block ioctl tests, clone/dedupe/trim tests, pagemap/procmap selftests, and 32-bit compat coverage.
