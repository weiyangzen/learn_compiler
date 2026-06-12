# Research: sources/linux/fs/orangefs/downcall.h

## Purpose
This header defines the kernel-facing downcall response structures sent by the OrangeFS userspace daemon back to the kernel. It provides fixed layouts for operation-specific response payloads and the top-level `struct orangefs_downcall_s`.

## Important APIs and Data Structures
Important structures include `orangefs_io_response`, `orangefs_lookup_response`, `orangefs_create_response`, `orangefs_symlink_response`, `orangefs_getattr_response`, `orangefs_mkdir_response`, `orangefs_statfs_response`, `orangefs_fs_mount_response`, `orangefs_getxattr_response`, `orangefs_listxattr_response`, `orangefs_param_response`, `orangefs_perf_count_response`, `orangefs_fs_key_response`, `orangefs_features_response`, and `orangefs_readdir_response_s`. The top-level `orangefs_downcall_s` contains operation type, status, optional trailer metadata, and a union of response bodies.

## Control Flow
The header itself has no executable flow. At runtime, `devorangefs-req.c` copies `orangefs_downcall_s` from userspace into a waiting `orangefs_kernel_op_s`. Callers then inspect `downcall.status` and the union member corresponding to their upcall type. READDIR responses are special: directory entries live in a separate trailer buffer whose first bytes are `struct orangefs_readdir_response_s`.

## Dependencies
The layouts depend on OrangeFS protocol types such as `orangefs_object_kref`, `orangefs_khandle`, `ORANGEFS_sys_attr_s`, `ORANGEFS_NAME_MAX`, and xattr sizing constants. The header is included by `orangefs-dev-proto.h`, making it part of the shared device protocol.

## Integration Points
All OrangeFS VFS operations that call `service_operation()` consume these responses. Lookup/create/mkdir/symlink use returned references, I/O uses `amt_complete`, getattr uses attributes and link target, statfs/mount use filesystem metadata, xattr/listxattr use variable data arrays, sysfs uses param/perf responses, and readdir uses trailer metadata.

## Risks
This is a userspace/kernel ABI surface, so field sizes, alignment, and 32/64-bit cleanliness are critical. The `trailer_buf` pointer in the downcall is kernel-owned after copying; userspace cannot supply a kernel pointer directly. READDIR trailer size validation is essential to avoid malformed or oversized data.

## Test and Build Signals
Build validation is successful inclusion from OrangeFS protocol and implementation files on 32-bit and 64-bit configurations. Runtime validation includes every operation type receiving the expected response union member, protocol compatibility between daemon and kernel, and READDIR trailer parsing through `dir.c`.
