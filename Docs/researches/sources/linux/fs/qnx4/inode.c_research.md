# Research: sources/linux/fs/qnx4/inode.c

## Purpose
`inode.c` implements QNX4 filesystem registration, mount validation, block mapping, inode loading, statfs, and inode cache management. The driver is read-only.

## Important APIs/Data Structures
Important APIs are `qnx4_block_map()`, `qnx4_iget()`, filesystem registration functions, and superblock operations `qnx4_sops`. The file uses `struct qnx4_sb_info`, `struct qnx4_inode_info`, raw `struct qnx4_inode_entry`, QNX4 extents, and extent blocks (`struct qnx4_xblk`).

## Control Flow
Mounting allocates `qnx4_sb_info`, sets block size and read-only flags, reads the superblock at block 1, and calls `qnx4_checkroot()`. Root validation checks the root entry and scans the root directory for `.bitmap`, caching that inode for statfs. The root inode is loaded through `qnx4_iget()`. File reads use `qnx4_get_block()`, which delegates to `qnx4_block_map()`; mapping first tries the inline extent and then walks extent blocks. `qnx4_iget()` reads the raw inode, fills VFS inode fields, copies raw metadata into private inode state, and installs operations by file type.

## Dependencies
The file depends on buffer-head I/O, block-device mounting, VFS inode/superblock APIs, fs_context, QNX4 on-disk definitions, and the directory/bitmap/namei functions in this directory.

## Integration Points
It registers filesystem type `qnx4`; directory inodes integrate with `dir.c` and `namei.c`, while statfs integrates with `bitmap.c`. The Makefile links these pieces into one module.

## Risks
The code trusts many QNX4 on-disk fields after basic root and extent signature checks. Several mount failure paths return without freeing already allocated `s_fs_info` until kill paths are reached, so error unwinding is delicate. Extent block read failures return negative values through an unsigned block-mapping API pattern.

## Test/Build Signals
Build signals include `qnx4_inode_cache` creation and filesystem registration. Runtime signals include read-only mount success, root directory containing `.bitmap`, regular file reads through extents, symlink handling, and `statfs()` reporting bitmap-derived free blocks.
