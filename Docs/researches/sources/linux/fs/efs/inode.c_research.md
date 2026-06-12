# Research: sources/linux/fs/efs/inode.c

## Purpose
This file reads EFS inodes from disk, initializes VFS inode operations, and maps logical file blocks through direct or indirect EFS extents.

## Important APIs/Data Structures
Public functions include `efs_iget` and `efs_map_block`. Static helpers include `extent_copy`, `efs_extent_check`, `_efs_bmap`, and `efs_read_folio`. It uses `struct efs_dinode`, `struct efs_inode_info`, `efs_extent`, and `struct efs_sb_info`.

## Control Flow
`efs_iget` uses `iget_locked`, computes the cylinder-group inode block and offset, reads the disk inode, converts mode, ownership, size, timestamps, device numbers, and extents, validates extent magic, and assigns VFS operations according to file type. Regular files use generic read-only file operations and EFS address-space ops; directories and symlinks get their own operation tables; special files are initialized with decoded device numbers. `efs_map_block` first checks cached direct extents for small files, then scans direct extents or indirect extent blocks to find the physical block for a logical block.

## Dependencies
The file depends on buffer-head block IO, endian conversions, SysV device number decoding, VFS inode cache helpers, block read helpers, and constants from EFS superblock private state.

## Integration Points
Superblock mount code calls `efs_iget` for the root inode, lookup calls it for directory entries, and file/directory/symlink IO calls `efs_map_block` through `efs_get_block` or `efs_bmap`.

## Risks
Extent mapping is the highest-risk area because it parses packed historical structures and indirect extent blocks. Corrupt extent counts, bad magic, or broken indirect layout return zero and can surface as read failures. Cached `lastextent` improves locality but must remain consistent with successful mappings.

## Test/Build Signals
Tests should mount images with direct and indirect extents, regular files, directories, symlinks, device nodes, bad extent magic, and unsupported inode modes. Read-only file content should match logical extent ordering.
