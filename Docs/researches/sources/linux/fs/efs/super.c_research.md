# Research: sources/linux/fs/efs/super.c

## Purpose
This file registers the EFS filesystem, manages EFS superblock private state and inode cache, validates SGI volume headers and EFS superblocks, mounts block devices read-only, and reports filesystem statistics.

## Important APIs/Data Structures
Important objects include `efs_fs_type`, `efs_superblock_operations`, `efs_export_ops`, and the `efs_inode_cachep` slab cache. Key functions include `efs_validate_vh`, `efs_validate_super`, `efs_fill_super`, `efs_get_tree`, `efs_reconfigure`, and `efs_statfs`.

## Control Flow
Module init creates the inode cache and registers the filesystem. Mount allocation creates `struct efs_sb_info`, sets time range and magic, enforces 512-byte block size, reads block zero as an SGI volume header, extracts the EFS partition offset if present, reads the EFS superblock, validates magic and core geometry fields, forces read-only mode, installs super and export operations, loads the root inode, and creates the root dentry. Reconfigure syncs and forces read-only flags. Kill-super tears down the block superblock and frees private state.

## Dependencies
The file depends on block-device mounting, buffer-head reads, SGI volume header structures from `linux/efs_vh.h`, EFS superblock state from `linux/efs_fs_sb.h`, exportfs helpers, and inode loading from `inode.c`.

## Integration Points
This is the filesystem registration entry point. It provides `statfs` data to VFS and export operations for NFS, and it creates root directory access through `efs_iget`.

## Risks
Mount validation must distinguish full disks with SGI labels from direct partitions. Several early error paths allocate `s_fs_info` before returning, so mount error cleanup depends on VFS kill paths. The filesystem is forcibly read-only; any future write support would need broad changes.

## Test/Build Signals
Tests should mount direct EFS partitions and SGI-labeled disks, reject bad checksums and invalid superblocks, verify forced read-only remount behavior, confirm root inode loading, and check `statfs` counts derived from group geometry.
