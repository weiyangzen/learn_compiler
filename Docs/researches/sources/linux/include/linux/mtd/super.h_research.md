# Research: sources/linux/include/linux/mtd/super.h

## Purpose
Declares filesystem superblock helpers for mounting filesystems directly on MTD devices.

## Important APIs/data structures
`get_tree_mtd()` resolves an MTD-backed mount for an `fs_context` using a caller-supplied fill-super callback. `kill_mtd_super()` tears down an MTD-backed superblock.

Local declaration scan: 1 macros, 1 struct declarations, 0 enum declarations. Notable declarations include structs `fs_context`.

## Control flow
An MTD-aware filesystem calls `get_tree_mtd()` from its mount/get-tree path; the helper locates the MTD device and invokes the filesystem fill callback. Unmount calls `kill_mtd_super()` to release superblock and MTD references.

## Dependencies
Forward declares `struct fs_context`, `struct mtd_info`, and `struct super_block`; implementation depends on VFS and MTD core. Direct include scan: `<linux/mtd/mtd.h>`, `<linux/fs.h>`, `<linux/mount.h>`.

## Integration points
Used by filesystems such as JFFS2-like MTD-backed filesystems that need VFS mount plumbing over raw flash devices.

## Risks
Mount code must manage MTD device references and error paths correctly. Fill-super callbacks must honor MTD geometry and readonly constraints.

## Test/build signals
Build signals are MTD filesystem compilation. Runtime signals include successful mount by MTD name/index, expected fill-super behavior, and clean unmount reference release.
