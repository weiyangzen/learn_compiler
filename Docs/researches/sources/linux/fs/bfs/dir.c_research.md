# Research: sources/linux/fs/bfs/dir.c

## Purpose
This file implements BFS directory VFS operations: readdir, create, lookup, link, unlink, rename, and directory entry scanning/insertion.

## Important APIs/Data Structures
It defines `bfs_dir_operations` and `bfs_dir_inops`. Private helpers are `bfs_add_entry`, `bfs_find_entry`, and `bfs_namecmp`. It manipulates on-disk `struct bfs_dirent` records and BFS private inode/superblock state.

## Control Flow
`bfs_readdir` walks fixed-size directory entries across the directory's contiguous block range and emits nonzero inode entries. `bfs_create` allocates the first free inode bit, initializes a VFS inode, marks it dirty, and inserts a directory entry. Lookup and unlink find entries under `bfs_lock`. Link adds a new entry and bumps link count. Rename rejects directories and unsupported flags, finds old/new entries, creates a replacement entry if needed, clears the old entry, and updates link counts.

## Dependencies
It depends on buffer-head reads/writes, little-endian BFS disk fields, VFS dentry/inode helpers, `mmb_mark_buffer_dirty`, generic directory operations, and the BFS-wide mutex.

## Integration Points
`inode.c` assigns `bfs_dir_inops` and `bfs_dir_operations` to directory inodes. `file.c` supplies file operation tables for newly created regular files. `bfs_iget` resolves inode numbers found in directory entries.

## Risks
BFS directories have fixed contiguous storage; `bfs_add_entry` returns `-ENOSPC` when no slot exists and does not allocate more directory blocks. Rename handling is limited and rejects directory renames. Correct locking is required to keep inode bitmap, directory entries, and link counts consistent.

## Test/Build Signals
Runtime signals include aligned `ctx->pos` validation, successful create/lookup/unlink/link/rename of regular files, metadata buffer dirtying for directory changes, and `-ENAMETOOLONG` for names beyond `BFS_NAMELEN`.
