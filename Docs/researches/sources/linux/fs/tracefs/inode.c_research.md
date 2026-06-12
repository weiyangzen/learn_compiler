# Research: sources/linux/fs/tracefs/inode.c

## Purpose
`inode.c` implements the tracefs filesystem: registration, mount option parsing, superblock setup, custom inode allocation, permission inheritance, tracefs file/directory creation helpers, recursive removal, and integration with eventfs.

## Important APIs/data structures
Public helpers include `tracefs_create_file()`, `tracefs_create_dir()`, `tracefs_create_instance_dir()`, `tracefs_remove()`, `tracefs_initialized()`, and internal helpers `tracefs_start_creating()`, `tracefs_end_creating()`, `tracefs_failed_creating()`, and `tracefs_get_inode()`. Core data includes `struct tracefs_inode`, `struct tracefs_fs_info`, global `tracefs_mount`, `tracefs_mount_count`, `tracefs_registered`, `tracefs_inode_cachep`, and the RCU-protected `tracefs_inodes` list.

## Control flow
`tracefs_init()` creates the inode cache, adds a sysfs mount point at `kernel_kobj/tracing`, registers the `tracefs` filesystem type, and marks it initialized. Mount setup allocates `tracefs_fs_info`, parses `uid`, `gid`, and `mode`, then uses `get_tree_single()` with `tracefs_fill_super()`. Filling the superblock calls `simple_fill_super()`, installs `tracefs_super_operations`, applies mount options, and installs dentry operations.

Creation helpers pin the filesystem with `simple_pin_fs()`, resolve a parent or root dentry, allocate a tracefs inode, set operations/private data/ownership, make the dentry persistent, emit fsnotify events, and return the dentry. Instance directories install mkdir/rmdir callbacks that temporarily drop inode locks before calling tracing instance operations. Removal pins tracefs and uses `simple_recursive_removal()`.

## Dependencies
The file depends on simplefs helpers, fs_context/parser APIs, sysfs mount-point creation, security lockdown, fsnotify, kobject infrastructure, seq_file option display, slab caches, and eventfs hooks declared in `internal.h`.

## Integration points
Tracing subsystems call `tracefs_create_file()` and directory helpers to populate tracefs. Eventfs relies on `tracefs_get_inode()` and creation helpers. Sysfs exposes the tracefs mount point. VFS remount calls `tracefs_reconfigure()`, which propagates UID/GID changes to all tracefs and eventfs inodes.

## Risks
Permission inheritance is stateful: `TRACEFS_UID_PERM_SET` and `TRACEFS_GID_PERM_SET` prevent remount defaults from overwriting explicit changes. The global inode list is updated under spinlock and walked with RCU during remount. Lock dropping around instance mkdir/rmdir relies on callback-side race handling. Lockdown mode disables tracefs creation paths.

## Test/build signals
Signals include mounting tracefs with `uid`, `gid`, and `mode`, remounting with changed options, creating/removing tracefs files and directories, instance mkdir/rmdir behavior, lockdown denial, recursive removal, and eventfs dentry lifecycle.
