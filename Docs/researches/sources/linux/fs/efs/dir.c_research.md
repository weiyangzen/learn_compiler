# Research: sources/linux/fs/efs/dir.c

## Purpose
This file implements directory file operations for EFS, especially `iterate_shared` support for reading IRIX EFS directory blocks.

## Important APIs/Data Structures
The exported tables are `efs_dir_operations` and `efs_dir_inode_operations`. The main function is `efs_readdir`. It parses `struct efs_dir` directory blocks, `struct efs_dentry` entries, slot offsets through `EFS_SLOTAT`, and inode numbers of type `efs_ino_t`.

## Control Flow
`efs_readdir` derives the directory block and slot from `ctx->pos`, reads each mapped directory block with `sb_bread(inode->i_sb, efs_bmap(inode, block))`, validates the block magic, then iterates populated slots. For each nonempty entry, it checks name length and bounds, emits the entry with `dir_emit`, advances `ctx->pos`, and continues to subsequent slots and blocks. It stops on read failure, invalid magic, signal-independent emit failure, or end of file.

## Dependencies
The file depends on buffer-head IO, block mapping from `efs_bmap`, directory layout constants from `efs.h`, and generic VFS directory helpers.

## Integration Points
`efs_iget` assigns these operations to directory inodes. Lookup support is provided by `efs_lookup` in `namei.c`, while readdir exposes entries to userspace via VFS directory iteration.

## Risks
Directory corruption can produce invalid magic, out-of-range name offsets, or excessive names; the code logs warnings/errors and stops or skips entries. `ctx->pos` encodes both block and slot, so compatibility depends on the 512-byte directory block and at-most-256-slot layout.

## Test/Build Signals
Tests should mount read-only EFS images, list directories with valid and invalid blocks, exercise partial `getdents` buffers where `dir_emit` returns false, and confirm `ctx->pos` resumes iteration at the expected slot.
