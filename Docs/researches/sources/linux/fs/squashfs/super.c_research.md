# Research: sources/linux/fs/squashfs/super.c

## Purpose
Implements SquashFS mount, superblock validation, option parsing, table initialization, VFS registration, statfs, and teardown.

## Important APIs/Data Structures
- `squashfs_fill_super()` is the main mount initializer.
- `squashfs_mount_opts` stores `errors=` behavior, decompressor thread ops, and numeric thread count.
- `squashfs_context_ops`, `squashfs_fs_type`, and `squashfs_super_ops` connect to the fs_context and VFS layers.
- `squashfs_inode_cachep` backs allocation of `struct squashfs_inode_info`.

## Control Flow
Filesystem context setup chooses default thread ops from Kconfig. Option parsing handles `errors=` and `threads=`. Mount reads the superblock via `squashfs_read_table()`, validates magic/version/compressor/block geometry/table ordering, creates caches and decompressor streams, reads xattr/id/export/fragment tables, creates the root inode, and installs the root dentry. Failure paths free every initialized component. Module init creates the inode cache and registers the filesystem; module exit unregisters and destroys it.

## Dependencies
Depends on block-device VFS mounting, fs_context parser APIs, decompressor registry, all SquashFS table readers, cache setup, inode reader, xattr handlers, and kernel module infrastructure.

## Integration Points
This file wires all other SquashFS components together. It sets `sb->s_op`, `sb->s_export_op`, `sb->s_xattr`, `sb->s_root`, `sb->s_fs_info`, and read-only filesystem flags.

## Risks
Mount validation is the main defense against malformed images; missed bounds checks would affect later metadata reads. Cleanup must tolerate partially initialized state. Thread mount options are compile-time dependent. `errors=panic` deliberately escalates later read failures.

## Test/Build Signals
Build as built-in and module. Runtime tests should mount valid images for every compressor/thread mode, remount/reconfigure `errors=`, inspect `/proc/mounts` options, run `statfs`, and test corrupt superblocks/table offsets for clean mount failure.
