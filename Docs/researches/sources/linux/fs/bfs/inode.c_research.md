# Research: sources/linux/fs/bfs/inode.c

## Purpose
This file implements BFS module registration, superblock mounting, inode cache management, inode load/write/evict, filesystem statistics, and mount context setup.

## Important APIs/Data Structures
Public API is `bfs_iget`; exported-to-local debug helper is `bfs_dump_imap`. Important private functions include `bfs_write_inode`, `bfs_evict_inode`, `bfs_fill_super`, `bfs_statfs`, inode cache init/destroy, and filesystem registration. It defines `bfs_sops` and `bfs_fs_type`.

## Control Flow
Mounting allocates `bfs_sb_info`, sets block size, reads and validates the superblock, computes last inode and free block counts, loads the root inode, verifies last block readability, scans inode table entries for corruption, marks used inode bits, counts free inodes, and computes `si_lf_eblk`. `bfs_iget` reads an on-disk inode, reconstructs mode from vtype plus permission bits, populates block range, uid/gid, size, block count, and timestamps. Writeback serializes an inode back to disk; eviction frees disk inode and block/inode accounting when link count drops to zero.

## Dependencies
It depends on buffer-head I/O, little-endian on-disk BFS structures from `linux/bfs_fs.h`, VFS inode/superblock APIs, writeback controls, inode slab caches, and BFS operation tables from `file.c` and `dir.c`.

## Integration Points
`module_init(init_bfs_fs)` registers `bfs_fs_type`; `get_tree_bdev` calls `bfs_fill_super`; directory and file code rely on `bfs_iget` and shared superblock state. `bfs_sops` connects inode allocation, writeback, eviction, statfs, and teardown to the VFS.

## Risks
Mount-time inode scanning must reject corrupted block ranges without leaking buffers or root dentries. Eviction updates free block and inode maps only for disk-backed inodes, so `i_dsk_ino` matters. Reconstructing file type from `i_vtype` intentionally ignores potentially garbage middle mode bits.

## Test/Build Signals
Runtime signals include mounting clean and unclean BFS images, rejecting bad magic/corrupt inode ranges, loading root inode, accurate statfs free counts, creating and deleting files updating bitmaps, and module init/exit creating and destroying the inode cache.
