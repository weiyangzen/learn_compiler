# Research: sources/linux/fs/qnx4/dir.c

## Purpose
`dir.c` implements directory iteration for QNX4 directories.

## Important APIs/Data Structures
It defines `qnx4_dir_operations` and `qnx4_dir_inode_operations`. The main routine is `qnx4_readdir()`, which reads directory blocks, interprets `union qnx4_directory_entry`, and emits names through `dir_emit()`.

## Control Flow
`qnx4_readdir()` walks from `ctx->pos` to `inode->i_size`. It maps each logical directory block through `qnx4_block_map()`, reads the disk block, computes the directory-entry index from the file position, and iterates entries in the block. `get_entry_fname()` filters empty/unused entries and returns the correct filename length. Inode numbers are computed directly for normal entries or through link-entry target block/index fields. Iteration stops when `dir_emit()` says the caller's buffer is full.

## Dependencies
The file depends on buffer-head reads, QNX4 block mapping, directory-entry definitions and helpers from `qnx4.h`, and VFS directory helpers.

## Integration Points
`qnx4_iget()` installs `qnx4_dir_operations` and `qnx4_dir_inode_operations` on directory inodes. `namei.c` uses the same on-disk directory-entry interpretation for lookup.

## Risks
Block mapping or buffer read failure currently returns 0 after logging, which can make directory read errors appear as end-of-directory to callers. Inode-number derivation must preserve QNX4's one-based block addressing adjustments.

## Test/Build Signals
Runtime signals include `readdir` listing short and linked names, stable `ctx->pos` advancement by `QNX4_DIR_ENTRY_SIZE`, and successful lookup of emitted entries through `qnx4_lookup()`.
