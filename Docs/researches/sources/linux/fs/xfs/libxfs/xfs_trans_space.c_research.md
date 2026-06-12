# Research: sources/linux/fs/xfs/libxfs/xfs_trans_space.c

## Purpose
This file computes filesystem block space reservations for namespace operations. Unlike log reservations, these functions estimate blocks that might be allocated for directory, inode, symlink, and parent-pointer metadata changes.

## Important APIs/Data Structures
- `xfs_parent_calc_space_res` computes space to add a parent pointer attribute.
- `xfs_create_space_res` and `xfs_mkdir_space_res` combine inode allocation, directory entry, and optional parent pointer space.
- `xfs_link_space_res` reserves directory entry and optional parent pointer space.
- `xfs_symlink_space_res` adds inode allocation, directory entry, symlink target blocks, and optional parent pointer space.
- `xfs_remove_space_res` and `xfs_rename_space_res` calculate unlink/rename block reservations, including parent-pointer cases.

## Control Flow
Each function composes macros from `xfs_trans_space.h` and conditionally adds parent-pointer attribute space when `xfs_has_parent(mp)` is true. Rename starts with remove plus target directory-entry space, then adds parent-pointer updates based on whiteout, target existence, and target name length.

## Dependencies
The file depends on mount geometry, directory/attribute btree geometry, bmap maxlevels, inode allocation geometry, and the parent-pointer feature predicate.

## Integration Points
Namespace operation callers use these functions to reserve filesystem blocks before starting transactions. They complement log reservations from `xfs_trans_resv.c`.

## Risks
The calculations assume parent pointers are first attributes and no larger than a block. Incorrect name lengths or feature checks can under-reserve metadata blocks. Rename parent-pointer accounting has multiple cases and can be easy to mismatch with actual deferred attribute updates.

## Test/Build Signals
Signals include namespace stress tests for create, mkdir, link, symlink, remove, and rename with and without parent pointers, plus ENOSPC behavior where block reservations must be accurate.
