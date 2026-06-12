# Research: sources/linux/fs/ioctl.c

## Purpose
This file implements the generic `ioctl(2)` syscall dispatch layer for common VFS ioctl commands, filesystem-specific fallback, fiemap helpers, clone/dedupe/preallocation wrappers, freeze/thaw commands, file flag/xattr dispatch, fs UUID/sysfs-path queries, and compat ioctl handling.

## Important APIs/Data Structures
- `SYSCALL_DEFINE3(ioctl)` is the native syscall entry point and calls LSM checks, `do_vfs_ioctl()`, then filesystem `->unlocked_ioctl` fallback.
- `vfs_ioctl()` invokes `file_operations->unlocked_ioctl` and normalizes `-ENOIOCTLCMD` to `-ENOTTY`.
- `fiemap_fill_next_extent()` and `fiemap_prep()` are exported helpers for filesystem `->fiemap` implementations.
- `ioctl_fibmap()`, `ioctl_fiemap()`, `ioctl_preallocate()`, `ioctl_file_clone*()`, and `ioctl_file_dedupe_range()` implement common file mapping, allocation, clone, and dedupe commands.
- `ioctl_fsfreeze()` and `ioctl_fsthaw()` drive superblock freeze/thaw operations.
- `compat_ptr_ioctl()` and `COMPAT_SYSCALL_DEFINE3(ioctl)` implement generic compat forwarding and special cases for integer or layout-sensitive commands.

## Control Flow
The native syscall obtains the file from the fd, calls `security_file_ioctl()`, and then invokes `do_vfs_ioctl()`. If the command is not handled generically, it falls back to `vfs_ioctl()`. The generic switch handles fd close-on-exec toggles, nonblocking/async flags, file size queries, freeze/thaw, fiemap, block size, clone/dedupe, regular-file read count, flag/xattr ioctls, fs UUID/sysfs path, and legacy regular-file preallocation commands.

Fiemap copies the userspace header, rejects excessive extent counts, initializes `fiemap_extent_info`, calls `inode->i_op->fiemap()`, then copies mapped extent count and flags back. `fiemap_fill_next_extent()` either counts extents or copies one `struct fiemap_extent`, adding implied flags such as `UNKNOWN`, `ENCODED`, or `NOT_ALIGNED` for certain extent properties. `fiemap_prep()` trims ranges to `s_maxbytes`, rejects unsupported flags, and optionally syncs dirty pages.

Compat ioctl mirrors the native path after `security_file_ioctl_compat()`, but handles `FICLONE` as an integer fd and x86_64 legacy preallocation structs with special 32-bit layout. For commands with compatible pointer arguments, it calls `do_vfs_ioctl()` with `compat_ptr()` and then falls back to `file_operations->compat_ioctl`.

## Dependencies
The file depends on descriptor lookup, LSM ioctl hooks, user-copy helpers, VFS inode/file operations, writeback, buffer-head block mapping, fallocate, clone/dedupe range helpers, freeze/thaw superblock APIs, file attribute ioctl helpers, fscrypt/fileattr headers, compat infrastructure, and architecture ioctl constants.

## Integration Points
Filesystems integrate by implementing `->unlocked_ioctl`, `->compat_ioctl`, `->fiemap`, `->freeze_fs`, `->freeze_super`, `->thaw_super`, allocation/clone/dedupe support, and file flag/xattr helpers. Userspace tools such as `fiemap`, `filefrag`, `xfs_io`, `fstrim`-adjacent utilities, `fsfreeze`, and reflink/dedupe callers exercise this layer.

## Risks
Compat handling is easy to get wrong: commands with integer arguments or layout-incompatible structs cannot use `compat_ptr_ioctl()`. `FIBMAP` is privileged because it exposes physical block layout and must retain `CAP_SYS_RAWIO`. Fiemap extent count overflow is bounded by `FIEMAP_MAX_EXTENTS`; changing this could reintroduce 32-bit overflow. Freeze/thaw capability checks use the superblock user namespace. Generic fallback converts `-ENOIOCTLCMD` to user-visible `-ENOTTY`, so filesystem ioctls must choose errors carefully.

## Test/Build Signals
Build signals include native and `CONFIG_COMPAT` compilation, plus x86_64 compat preallocation cases when enabled. Runtime tests should cover unknown ioctl fallback, `FIONBIO`/`FIOASYNC`, `FIBMAP` permissions, fiemap count-only and extent-copy modes, unsupported fiemap flags, clone and clone-range errors, dedupe result copy-back, freeze/thaw permission and unsupported-superblock cases, fs UUID/sysfs path ioctls, and compat behavior for pointer and non-pointer commands.
