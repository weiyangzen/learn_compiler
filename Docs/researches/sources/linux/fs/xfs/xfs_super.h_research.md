# Research: sources/linux/fs/xfs/xfs_super.h

## Purpose
`xfs_super.h` declares public superblock integration helpers and build-option strings used by the XFS module. It centralizes conditional feature text and small configuration-dependent wrappers for quota, ACL, realtime, scrub, repair, warning, fatal assert, and debug support.

## Important APIs/Data Structures
- `XFS_BUILD_OPTIONS`: compile-time feature string printed during module initialization.
- `XFS_WQFLAGS(wqflags)`: adds `WQ_SYSFS` for debug builds so workqueues are sysfs-visible.
- `XFS_M(sb)`: converts a Linux `super_block` to the XFS `struct xfs_mount`.
- Declarations for `xfs_flush_inodes`, `xfs_set_inode_alloc`, `xfs_reinit_percpu_counters`, `xfs_debugfs_mkdir`, `xfs_export_operations`, `xfs_quotactl_operations`, and `xfs_discard_wq`.
- Conditional quota and ACL helpers, including no-op fallbacks when features are not compiled.

## Control Flow
The header provides compile-time selection rather than runtime flow. `xfs_super.c` consumes the strings during `init_xfs_fs`, uses `XFS_WQFLAGS` when allocating workqueues, uses `XFS_M` throughout VFS callbacks, and relies on the conditional wrappers to keep feature-disabled builds simple.

## Dependencies
It depends on Linux exportfs declarations and forward declarations of XFS mount, inode, buffer target, and block device structures. The macro definitions depend on Kconfig symbols such as `CONFIG_XFS_QUOTA`, `CONFIG_XFS_POSIX_ACL`, `CONFIG_XFS_RT`, `CONFIG_XFS_ONLINE_SCRUB`, and `DEBUG`.

## Integration Points
This header is the interface between `xfs_super.c` and other XFS modules that need superblock-level helpers or global workqueues. The exported operations connect XFS with Linux NFS export and quota control paths. `set_posix_acl_flag` is used during superblock fill to reflect ACL support in `sb->s_flags`.

## Risks
Feature string and wrapper drift can misrepresent the compiled module or hide missing functionality in disabled builds. `XFS_M` assumes `s_fs_info` is a valid `struct xfs_mount`; callers must not use it before mount setup has installed that pointer or after teardown has cleared ownership.

## Test/Build Signals
The key signals are successful compilation across feature combinations and the module boot log line showing correct `XFS_BUILD_OPTIONS`. Runtime checks include ACL flag behavior, quota operation availability, debug workqueue sysfs visibility in debug builds, and correct use of `XFS_M` in superblock callbacks.
