# Research: sources/linux/fs/bfs/file.c

## Purpose
This file implements BFS regular file operations and block mapping/allocation for reads and writes.

## Important APIs/Data Structures
It defines `bfs_file_operations`, `bfs_aops`, and the empty `bfs_file_inops` declaration. Key helpers include `bfs_get_block`, `bfs_move_block`, `bfs_move_blocks`, `bfs_writepages`, `bfs_read_folio`, `bfs_write_begin`, and `bfs_bmap`.

## Control Flow
Read mapping grants blocks within the inode's current contiguous start/end range. Write mapping extends in place if the file is the last allocated file; otherwise it moves the whole file to the next free area after `si_lf_eblk`, then maps the requested block. Address-space operations route generic reads, writes, writepages, and bmap through `bfs_get_block`.

## Dependencies
It depends on generic VFS file operations, mpage writeback, block folio helpers, buffer heads, and BFS superblock accounting under `bfs_lock`.

## Integration Points
`inode.c` assigns `bfs_file_operations` and `bfs_aops` to regular inodes. `dir.c` assigns the same operations to newly created files. Superblock free block accounting in `bfs_sb_info` is updated here and later written back through inode write/evict paths.

## Risks
BFS stores each file contiguously, so extending non-last files requires moving all existing blocks and can fail or expose corruption if block copying fails. The code comments note an assumption that inode writeback cannot update `i_blocks` while allocation is in progress. Free-block accounting must match moved and extended ranges.

## Test/Build Signals
Runtime signals include reading existing files, extending the last file without moving, extending earlier files by moving them, write failure truncating page cache beyond `i_size`, and `-ENOSPC` when there is no contiguous space.
