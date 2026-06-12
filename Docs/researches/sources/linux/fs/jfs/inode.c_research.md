# Research: sources/linux/fs/jfs/inode.c

## Purpose
This file implements core JFS inode lifecycle, writeback, block mapping, address-space operations, direct I/O recovery, and truncation. It connects on-disk inode loading to VFS operation tables and connects page-cache I/O to the JFS extent allocator.

## Important APIs/Data Structures
Key exported functions are `jfs_iget`, `jfs_commit_inode`, `jfs_write_inode`, `jfs_evict_inode`, `jfs_dirty_inode`, `jfs_get_block`, `jfs_truncate_nolock`, and `jfs_truncate`. The exported `jfs_aops` table wires page-cache operations. The implementation uses `struct jfs_inode_info`, JFS commit flags, extent descriptors (`xad_t`), and inode read/write locks.

## Control Flow
`jfs_iget` uses `iget_locked`, reads the dinode via `diRead`, then assigns VFS operations based on file type, including fast symlink setup for inline symlink data. `jfs_commit_inode` skips clean/deleted/read-only inodes, otherwise starts a transaction, locks `commit_mutex`, retests dirty state, commits, and ends the transaction. Writeback delegates to this commit path or flushes the journal for already-committed dirty-list entries. Eviction truncates pages, frees zero-link files and disk inodes, releases quotas, clears the inode, and drops active allocation-group accounting.

## Dependencies
The file depends on JFS inode, imap, extent, unicode, dmap, debug, and transaction-related interfaces. It uses Linux mpage, buffer-head, page-cache, direct-I/O, quota, and writeback APIs.

## Integration Points
`file.c` operation tables are installed from `jfs_iget`. Page-cache reads/writes/direct I/O call `jfs_get_block`, which uses `xtLookup`, `extHint`, `extAlloc`, and `extRecord`. Truncate calls into `xtTruncate` under transactions. Superblock writeback and eviction paths call the lifecycle functions here.

## Risks
Block mapping must handle `XAD_NOTRECORDED` extents: reads treat them as holes, writes record them and mark buffers new. Direct I/O failures after extending writes must trim instantiated blocks beyond `i_size`. Truncation may be non-atomic and loops until the target length is reached. Lock ordering around `txBegin`, `commit_mutex`, and inode read/write locks is critical.

## Test/Build Signals
Tests should cover inode load for regular files, directories, long and fast symlinks, special files, and invalid modes; buffered read/write block mapping; direct-I/O extending write failures; writeback of clean versus dirty JFS inodes; eviction of zero-link files; and repeated truncation of multi-extent files.
