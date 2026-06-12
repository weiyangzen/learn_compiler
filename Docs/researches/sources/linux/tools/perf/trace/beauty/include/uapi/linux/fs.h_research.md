# Research: sources/linux/tools/perf/trace/beauty/include/uapi/linux/fs.h

## Purpose

`fs.h` is a broad filesystem UAPI header defining generic file, block-device, filesystem-attribute, clone/dedupe, pagemap, procmap, and per-I/O flag interfaces. In the perf trace beauty copy, it gives syscall and ioctl decoders a compact source for stable Linux filesystem ABI names.

## Important APIs and Data Structures

- Basic constants include open-file limits, block size, seek modes (`SEEK_*`), rename flags, and `PROCFS_ROOT_INO`.
- Generic structs include `file_clone_range`, `fstrim_range`, `fsuuid2`, `fs_sysfs_path`, `logical_block_metadata_cap`, `file_dedupe_range_info`, `file_dedupe_range`, `files_stat_struct`, `inodes_stat_t`, `fsxattr`, and `file_attr`.
- Filesystem xflags include `FS_XFLAG_*` for realtime, preallocation, immutable, append, sync, noatime, nodump, project inheritance, DAX, verity, and related states.
- Block and filesystem ioctls include `BLK*`, `FIBMAP`, `FIGETBSZ`, `FIFREEZE`, `FITHAW`, `FITRIM`, `FICLONE`, `FICLONERANGE`, `FIDEDUPERANGE`, `FS_IOC_*`, `PAGEMAP_SCAN`, `PROCMAP_QUERY`, and `FS_IOC_SHUTDOWN`.
- Inode flags include `FS_*_FL` values for `FS_IOC_GETFLAGS` / `FS_IOC_SETFLAGS`, with user-visible and user-modifiable masks.
- Per-I/O flags use `__kernel_rwf_t` and `RWF_*` bits for high priority, sync modes, nowait, append/noappend, atomic writes, cache dropping, and no-signal pipe/socket writes.
- `struct page_region` and `struct pm_scan_arg` define pagemap scan input/output. `struct procmap_query` defines binary VMA query/filter output for `/proc/<pid>/maps`.

## Control Flow

Most interfaces are ioctl-driven. Userspace selects an ioctl number, passes the matching fixed or variable-size struct, and the kernel fills output fields, updates status fields, or mutates filesystem/device state. Clone/dedupe ioctls describe source and destination ranges; pagemap/procmap ioctls describe a query range and receive compact result records. Per-I/O `RWF_*` flags flow through `preadv2()`/`pwritev2()` style syscalls and alter one operation without changing the open file status.

## Dependencies

The header includes `<linux/limits.h>`, `<linux/ioctl.h>`, and `<linux/types.h>`. For non-kernel users it also includes `<linux/fscrypt.h>` and `<linux/mount.h>`, tying filesystem ioctls to encryption and mount flag definitions.

## Integration Points

Perf trace can decode many ioctl command numbers and argument flags from this file. The interfaces integrate with VFS inode attributes, block devices, btrfs-compatible dedupe, fiemap, fscrypt, procfs pagemap/maps inspection, direct I/O alignment reporting, logical block metadata, filesystem labels/UUIDs, and mount definitions imported from `mount.h`.

## Risks

This header is ABI-sensitive and comments warn against changing generic filesystem ioctls without linux-fsdevel and linux-api review. Several flag spaces are nearly exhausted or historically tied to ext filesystem on-disk encodings. Variable-length structs such as `file_dedupe_range`, `pm_scan_arg`, and `procmap_query` require careful size, pointer, and reserved-field handling. Some ioctls use `size_t` in command encoding, which can affect compat decoding.

## Test and Build Signals

Build signals include successful preprocessing with ioctl macros, mount flags, fscrypt declarations, and fixed-width types. Runtime signals include perf trace decoding ioctl numbers and `RWF_SUPPORTED` bits, filesystem tests for clone/dedupe/freeze/trim behavior, pagemap/procmap queries returning bounded data and correct errors, and ABI tests ensuring reserved fields must be zero where documented.
