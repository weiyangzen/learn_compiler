# Research: sources/linux/fs/freevxfs/vxfs_super.c

## Purpose
This file implements FreeVxFS module initialization, filesystem registration, superblock fill, statfs, remount behavior, inode cache management, and mount context operations.

## Important APIs/Data Structures
Important functions include `vxfs_fill_super()`, `vxfs_try_sb_magic()`, `vxfs_get_tree()`, `vxfs_init_fs_context()`, `vxfs_put_super()`, `vxfs_statfs()`, `vxfs_reconfigure()`, `vxfs_alloc_inode()`, `vxfs_free_inode()`, `vxfs_init()`, and `vxfs_cleanup()`. Key data structures are `vxfs_super_ops`, `vxfs_context_ops`, `vxfs_fs_type`, `vxfs_inode_cachep`, and `struct vxfs_sb_info`.

## Control Flow
Module init creates the `vxfs_inode` slab cache and registers filesystem type `vxfs`. Mount context setup installs `vxfs_context_ops`, and `get_tree_bdev()` calls `vxfs_fill_super()` for block-device mounts. Fill-super forces read-only mode, allocates superblock-private state, sets initial block size, probes little-endian magic at block 1 and big-endian magic at block 8, validates VxFS version, sets final block size, reads the OLT, reads fileset headers, loads the root inode, and creates the root dentry.

Unmount calls `vxfs_put_super()` to iput metadata inodes, release the raw superblock buffer, and free private state. Module exit unregisters the filesystem, waits for RCU inode frees, and destroys the inode cache.

## Dependencies
Dependencies include block-device mount helpers, buffer-head superblock reads, VFS super operations, fs_context, slab caches, `vxfs_read_olt()`, `vxfs_read_fshead()`, and inode helpers.

## Integration Points
The file registers with the global filesystem registry implemented by `fs/filesystems.c`. VFS mount, statfs, remount/reconfigure, inode allocation, and inode eviction all enter through tables defined here.

## Risks
Mount compatibility depends on supported superblock locations, endianness, and versions. Cleanup paths must release partially initialized metadata inodes and buffers. The driver always sets `SB_RDONLY`, so write-capable expectations must be rejected at mount/reconfigure behavior level.

## Test/Build Signals
Build signals include module aliases `vxfs` and the `freevxfs` module. Runtime signals include successful `mount -t vxfs`, readonly superblock flags, statfs values from the raw superblock, warnings for wrong magic or unsupported versions, and clean module unload after `unregister_filesystem()` and `rcu_barrier()`.
