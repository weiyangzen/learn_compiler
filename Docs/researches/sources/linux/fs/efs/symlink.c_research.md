# Research: sources/linux/fs/efs/symlink.c

## Purpose
This file implements symlink page reads for EFS symlink inodes.

## Important APIs/Data Structures
The exported address-space operations table is `efs_symlink_aops`, with `.read_folio = efs_symlink_read_folio`. It uses `struct folio`, `struct buffer_head`, inode size, and EFS block mapping through `efs_bmap`.

## Control Flow
`efs_symlink_read_folio` maps the target folio address, rejects symlink targets larger than two 512-byte EFS blocks with `-ENAMETOOLONG`, reads the first block through `sb_bread`, copies up to 512 bytes, optionally reads and copies the second block, appends a NUL terminator at `link[size]`, and completes the folio with success or failure via `folio_end_read`.

## Dependencies
The file depends on buffer-head reads, page cache helpers, EFS block mapping, and symlink inode setup in `efs_iget`.

## Integration Points
`efs_iget` assigns `page_symlink_inode_operations`, disables highmem for symlink inodes, and installs `efs_symlink_aops`. VFS symlink resolution then pulls link data through this read-folio callback.

## Risks
The implementation assumes EFS symlink targets fit in at most two filesystem blocks. Corrupt images with missing mapped blocks produce `-EIO`. The function writes a terminator after `size` bytes, so folio capacity and the size bound are essential.

## Test/Build Signals
Tests should cover one-block symlinks, two-block symlinks, oversized symlinks returning `-ENAMETOOLONG`, missing mapped blocks returning `-EIO`, and path resolution through VFS.
