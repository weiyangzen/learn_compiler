# Research: sources/linux/include/linux/stat.h

## Purpose
This header defines kernel-internal file status data and helper constants layered over architecture and UAPI stat definitions.

## Important APIs/Data Structures
Important macros include `S_IRWXUGO`, `S_IALLUGO`, `S_IRUGO`, `S_IWUGO`, `S_IXUGO`, `UTIME_NOW`, `UTIME_OMIT`, `KSTAT_ATTR_FS_IOC_FLAGS`, `KSTAT_ATTR_VFS_FLAGS`, `STATX_CHANGE_COOKIE`, and `STATX_ATTR_CHANGE_MONOTONIC`. The central data structure is `struct kstat`.

## Control Flow
There is no runtime control flow. Filesystems and VFS code fill `struct kstat`, setting `result_mask`, mode, ownership, timestamps, size, block, mount, change-cookie, DIO alignment, and atomic-write fields for later export.

## Dependencies
It depends on architecture stat definitions, UAPI stat constants, kernel types, time types, and UID/GID wrappers.

## Integration Points
The VFS, filesystems, NFS server code, and statx syscall conversion paths use `struct kstat` as the kernel-side file status contract.

## Risks
Risks include omitting `result_mask` bits for populated fields, mismatching attribute masks, incorrect timestamp or ID conversions, and exposing unsupported alignment or atomic-write values.

## Test/Build Signals
Signals include stat/statx syscall tests, filesystem attribute tests, NFS export behavior, DIO alignment reporting, and atomic-write field validation where supported.
