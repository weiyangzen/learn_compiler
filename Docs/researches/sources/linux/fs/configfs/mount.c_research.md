# Research: sources/linux/fs/configfs/mount.c

## Purpose
This file registers and mounts the configfs filesystem, creates the root configfs group, manages the dirent cache, and provides pin/release helpers for internal users.

## Important APIs/Data Structures
- `CONFIGFS_MAGIC` identifies configfs superblocks.
- `configfs_mount` and `configfs_mnt_count` support `simple_pin_fs()` users.
- `configfs_dir_cachep` allocates `struct configfs_dirent` objects.
- `configfs_root_group` and `configfs_root` define the in-memory root item and root dirent.
- `configfs_fs_type` registers the `"configfs"` filesystem.

## Control Flow
`configfs_init()` creates the dirent kmem cache, creates the `/sys/kernel/config` mount point, and registers the filesystem. Mounting calls `configfs_fill_super()`, which initializes superblock fields, creates the root directory inode and dentry, initializes the root group, assigns root dentry data, and sets default dentry operations.

`configfs_pin_fs()` pins a configfs mount and returns the root dentry; `configfs_release_fs()` drops the pin. Exit unregisters the filesystem, removes the sysfs mount point, and destroys the dirent cache.

## Dependencies
It depends on VFS single-superblock mounting, sysfs mount-point helpers, configfs inode/dir/dentry operations, and slab caches.

## Integration Points
`dir.c` uses `configfs_pin_fs()` for subsystem registration and dependency operations. External users mount the registered filesystem type. The sysfs mount point exposes the conventional `/sys/kernel/config` location.

## Risks
Root dirent and root group are statically allocated, so release paths must not treat them like kmem-cache dirents. Pin counts must be balanced or configfs mounts may persist unexpectedly. Initialization unwind must remove sysfs mount points and caches in reverse order.

## Test/Build Signals
Build configfs built-in and as module. Runtime checks include mounting/unmounting configfs, presence/removal of `/sys/kernel/config`, successful internal pin/release during subsystem registration, and module unload after all subsystems unregister.
