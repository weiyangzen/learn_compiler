# Research: sources/linux/fs/efs/file.c

## Purpose
This file implements block mapping helpers used by regular file reads and directory block reads in the read-only EFS filesystem.

## Important APIs/Data Structures
The exported functions are `efs_get_block` and `efs_bmap`. They accept VFS `struct inode`, logical block numbers, and `struct buffer_head` results, and route mapping through `efs_map_block`.

## Control Flow
`efs_get_block` rejects create requests with `-EROFS`, ignores reads beyond `inode->i_blocks`, maps valid logical blocks to physical blocks with `efs_map_block`, and calls `map_bh` when a physical block is found. `efs_bmap` validates nonnegative logical blocks, checks EOF, and returns the physical block number from `efs_map_block` or zero on failure.

## Dependencies
The code depends on buffer-head mapping, EFS extent mapping from `inode.c`, and block count fields initialized by `efs_iget`.

## Integration Points
`efs_get_block` is used by `block_read_full_folio` and `generic_block_bmap` through EFS address-space operations. `efs_bmap` is used by directory and symlink readers to issue direct `sb_bread` calls for metadata-like file contents.

## Risks
The filesystem is read-only, so any `create` request must fail. Returning zero for unmapped or out-of-range blocks is interpreted as a hole or failure depending on caller, so callers must validate directory/symlink data. Debug-only warning code references variables that are only meaningful when compiled with DEBUG.

## Test/Build Signals
Tests should include regular-file reads, bmap requests, reads beyond EOF, and attempts to use write/create paths that should return `-EROFS`.
