# Research: sources/linux/fs/jfs/super.c

## Purpose
`super.c` provides JFS filesystem registration, mount/remount parsing, superblock lifecycle operations, freeze/unfreeze, sync, statfs, quota integration, inode cache management, and module initialization/exit.

## Important APIs and Data Structures
Key operation tables are `jfs_super_operations`, `jfs_export_operations`, `jfs_context_ops`, and `jfs_fs_type`. `struct jfs_context` stores parsed mount options before they are applied to `struct jfs_sb_info`.

Important functions include `jfs_parse_param`, `jfs_reconfigure`, `jfs_fill_super`, `jfs_put_super`, `jfs_statfs`, `jfs_sync_fs`, `jfs_freeze`, `jfs_unfreeze`, `jfs_init_fs_context`, `init_jfs_fs`, and `exit_jfs_fs`. When quotas are enabled, `jfs_quota_read`, `jfs_quota_write`, `jfs_quota_on`, `jfs_quota_off`, and `jfs_get_dquots` integrate JFS with dquot.

## Control Flow
Mount setup allocates `jfs_sb_info`, transfers parsed options, verifies discard support, installs superblock methods, creates the direct-mapping inode for metadata IO, calls `jfs_mount`, optionally calls `jfs_mount_rw`, loads the root inode, and creates `s_root`. Failure paths unwind the direct inode, NLS table, and private superblock info.

Remount/reconfigure syncs the filesystem, applies option state, handles online resize through `jfs_extendfs`, transitions read-only to read-write with metadata invalidation and `jfs_mount_rw`, transitions writeable to read-only through quota suspend and `jfs_umount_rw`, and remounts when integrity mode changes.

Module initialization creates the JFS inode slab cache, initializes metapage and transaction subsystems, starts IO, commit, and sync kernel threads, initializes proc support when configured, and registers the filesystem. Exit stops subsystems and threads, unregisters the filesystem, drains RCU inode frees, and destroys the cache.

## Dependencies
Linux dependencies include fs context parsing, module parameters, kthreads, quota, buffer heads, exportfs, crc32, block device helpers, and seq files. JFS dependencies include mount/unmount, logs, transactions, metapages, inode/map code, xattr handlers, ACL support, and debug logging.

## Integration Points
VFS reaches this file through the `jfs` file system type and `super_operations`. `namei.c` provides NFS export helpers used by `jfs_export_operations`. `xattr.c` supplies `jfs_xattr_handlers`. `resize.c` is called from remount option handling. `symlink.c` and directory/file operation tables are reached after root and child inode setup elsewhere.

## Risks
Mount and remount error paths must not leak the direct inode, NLS tables, quota state, or private superblock memory. Read-write transitions must coordinate log state and quota state. Error policy in `jfs_handle_error` can continue, remount read-only, or panic. Module init has multiple kthread startup failure points that must stop already-created threads in reverse order.

## Test/Build Signals
Build signals include successful compilation with and without `CONFIG_QUOTA`, `CONFIG_JFS_POSIX_ACL`, `CONFIG_JFS_DEBUG`, and proc/statistics options. Runtime signals include mounting read-only and read-write JFS volumes, remounting with `errors=`, `integrity`, `iocharset`, `discard`, and `resize`, quota file IO, freeze/unfreeze, sync, statfs values, and clean module load/unload.
