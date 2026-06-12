# Research: sources/linux/fs/ext2/super.c

## Purpose
This file implements ext2 filesystem registration, mount-context parsing, superblock loading, remount handling, sync/freeze/statfs behavior, NFS export support, quota file I/O, and in-core inode cache setup. It is the central bridge between the VFS superblock lifecycle and ext2 on-disk metadata.

## Important APIs and Data Structures
Key public entry points include `ext2_error()`, `ext2_msg()`, `ext2_update_dynamic_rev()`, and `ext2_sync_super()`. Important VFS tables are `ext2_sops`, `ext2_export_ops`, `ext2_context_ops`, and `ext2_fs_type`. `struct ext2_fs_context` carries parsed mount options before they are applied to `struct ext2_sb_info`; the file also manages the `ext2_inode_cachep` slab for `struct ext2_inode_info`.

## Control Flow
Module init creates the inode cache and registers the `ext2` filesystem. New mounts allocate an `ext2_fs_context`, parse fs parameters, call `get_tree_bdev()`, and then `ext2_fill_super()` reads the disk superblock, validates feature flags and geometry, loads group descriptors, initializes counters, xattr cache, quota hooks, root inode, and VFS operation tables. Sync and freeze paths update the on-disk superblock state, while reconfigure/remount paths reconcile new mount options with read-only transitions, quotas, DAX immutability, and unsupported feature checks.

## Dependencies
The file depends on core VFS mount APIs, block-device buffer heads, fs parser APIs, exportfs, quotas, DAX, percpu counters, random generation, and ext2-local declarations from `ext2.h`, `xattr.h`, and `acl.h`. Optional code is gated by quota, DAX, xattr, and POSIX ACL Kconfig symbols.

## Integration Points
`sb->s_op`, `sb->s_export_op`, `sb->s_xattr`, quota hooks, and `file_system_type` registration expose ext2 to VFS, NFS export, xattr, and quota subsystems. The group descriptor and counter setup feeds allocation and inode lookup code elsewhere in ext2. `ext2_error()` controls error policy by marking the filesystem erroneous, syncing the superblock, panicking, or remounting read-only according to mount options.

## Risks
Mount validation is safety-critical because incorrect geometry, group descriptor, feature, or blocksize handling can mount corrupted storage or reject valid filesystems. DAX is only allowed with a DAX-capable device and page-sized ext2 blocks. Quota reads and writes bypass normal pagecache locking and rely on quota serialization. Remount transitions must preserve mount-state and quota consistency while avoiding unsupported live DAX changes.

## Test and Build Signals
Build signals include successful ext2 module or built-in compilation with combinations of `CONFIG_QUOTA`, `CONFIG_EXT2_FS_XATTR`, `CONFIG_EXT2_FS_POSIX_ACL`, and `CONFIG_FS_DAX`. Runtime signals include mounting clean and dirty ext2 images, rejecting unsupported incompat/ro-compat features for read-write mounts, remounting read-only/read-write, `statfs` reporting sane counts, quota on/off preserving inode flags, and xattr cache allocation and teardown on mount/unmount.
