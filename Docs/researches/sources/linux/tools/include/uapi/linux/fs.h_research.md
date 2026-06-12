# Research: sources/linux/tools/include/uapi/linux/fs.h

## Purpose

`fs.h` defines generic filesystem and block-device UAPI constants, ioctl numbers, file clone/dedupe structures, inode flags, per-I/O flags, pagemap scan arguments, and `/proc/<pid>/maps` query structures.

## Important APIs and Data Structures

Important structures include `file_clone_range`, `fstrim_range`, `fsuuid2`, `fs_sysfs_path`, `file_dedupe_range_info`, `file_dedupe_range`, `files_stat_struct`, `inodes_stat_t`, `fsxattr`, `page_region`, `pm_scan_arg`, and `procmap_query`. Important macros include seek constants, rename flags, block ioctls (`BLK*`), filesystem ioctls (`FS_IOC_*`, `FICLONE`, `FIDEDUPERANGE`, `FITRIM`), inode flags (`FS_*_FL`), `RWF_*`, `PAGEMAP_SCAN`, and `PROCMAP_QUERY`.

## Control Flow

The header describes ioctl-driven flows: callers fill an input structure, issue an ioctl, and read output fields updated by the kernel. Pagemap scanning returns categorized page ranges, while procmap queries locate VMAs and optionally copy names or ELF build IDs into caller buffers.

## Dependencies

It includes `<linux/limits.h>`, `<linux/ioctl.h>`, `<linux/types.h>`, and, for non-kernel users, `fscrypt.h` and `mount.h`.

## Integration Points

This is a central contract for filesystems, block devices, fscrypt inclusion, mount flags, clone/dedupe tools, memory-map inspection, and file attribute utilities.

## Risks

Several structs contain flexible arrays or user pointers encoded as `__u64`. Reserved fields must be zeroed. Some flags are historical on-disk ext-family encodings, so extending or repurposing them is risky.

## Test and Build Signals

Signals include successful ioctl compilation, clone/dedupe/trim integration tests, flag get/set compatibility, pagemap scan validation, and procmap queries returning stable VMA fields, names, and build IDs.
