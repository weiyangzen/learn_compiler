# Research: sources/linux/fs/fat/nfs.c

## Purpose
`nfs.c` implements FAT export operations for NFS, including standard inode-number handles and a `nostale_ro` mode that encodes directory-entry positions to reduce stale handle behavior on read-only exports.

## Important APIs/Data Structures
- `struct fat_fid` stores generation, inode position, and optional parent position/generation.
- `fat_export_ops` uses generic inode-number file handles.
- `fat_export_ops_nostale` uses FAT-specific position-based handles.
- `fat_dget()` looks up directory inodes by logical start cluster.
- `__fat_nfs_get_inode()` resolves handles, optionally rebuilding inodes from directory entries.
- `fat_rebuild_parent()` reconstructs a parent inode for disconnected directories.

## Control Flow
Standard export mode delegates file-handle encoding and decoding to generic helpers over inode numbers. `nostale_ro` encodes `i_pos` and generation, and optionally the parent's `i_pos` and generation. Decode reconstructs `i_pos`, attempts `fat_iget()`, and if missing reads the directory entry and calls `fat_build_inode()` unless the entry is free.

Parent lookup reads the child directory's `..` entry, finds the parent by start cluster in the directory hash, and in `nostale_ro` can rebuild the parent by scanning a dummy grandparent directory.

## Dependencies
The file depends on `fat.h`, exportfs helpers, inode hashes maintained by `inode.c`, directory scans from `dir.c`, and cluster/start helpers from the shared header.

## Integration Points
`inode.c` selects `fat_export_ops_nostale` when the `nfs=nostale_ro` option is set and forces the superblock read-only. Directory inodes are attached to `dir_hashtable` by `fat_attach()` when NFS support is enabled.

## Risks
FAT lacks stable native inode numbers, so handle stability depends on either VFS inode lifetime or on-disk directory positions. `nostale_ro` avoids some stale handles but is read-only and can rebuild from directory entries only if they still exist. Parent rebuilding uses dummy inodes and directory scanning, so corrupted `.`/`..` entries or reused clusters can mislead reconnection.

## Test/Build Signals
No direct tests are present. Signals come from NFS export mount options, file-handle encode/decode operations, disconnected dentry reconnection, read-only enforcement for `nostale_ro`, and directory hash attachment during inode lifecycle.
