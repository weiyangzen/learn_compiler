# Research: sources/linux/fs/qnx6/inode.c

## Purpose
`inode.c` implements QNX6 filesystem registration, mount parsing, superblock validation, endian handling setup, block mapping, inode loading, statfs, and inode cache management. The driver is read-only.

## Important APIs/Data Structures
Important APIs are `qnx6_iget()`, `qnx6_block_map()`, `qnx6_private_inode()`, and the filesystem registration lifecycle. Core structures include `struct qnx6_sb_info`, `struct qnx6_inode_info`, `struct qnx6_context`, and QNX6 superblock/root-node/inode structures. The mount option is `mmi_fs`.

## Control Flow
Mounting allocates private superblock state, sets a 512-byte initial block size, optionally delegates MMI superblock handling, checks superblock #1 and #2 signatures/checksums, selects the higher-serial active superblock, enforces pointer-level limits, sets read-only VFS flags, creates private inodes for the inode table and longfile area, loads the root inode, and validates that root starts with `.` and `..`. Block mapping resolves direct root pointers and indirect levels using `s_ptrbits`. `qnx6_iget()` reads inode records from the private inode table mapping, fills VFS fields with endian conversion, and installs file operations by inode mode.

## Dependencies
The file depends on block-device mounting, buffer-head reads, CRC32, pagecache/folios, mpage reads, fs_context parsing, and QNX6 endian helpers in `qnx6.h`.

## Integration Points
It registers filesystem type `qnx6`, calls `qnx6_mmi_fill_super()` for MMI mode, installs directory operations from `dir.c`, and provides inode loading used by `namei.c`.

## Risks
Mount correctness depends on selecting the right active superblock and recalculating block offsets after changing block size. `qnx6_block_map()` must reject unused block pointers and too-large logical block indexes. Cleanup paths must release superblock buffers and private inodes in the right order.

## Test/Build Signals
Runtime signals include successful read-only mount, checksum rejection for corrupt superblocks, active superblock selection logs, valid statfs counts, file reads through direct/indirect block mapping, and mount option display of `mmi_fs`.
