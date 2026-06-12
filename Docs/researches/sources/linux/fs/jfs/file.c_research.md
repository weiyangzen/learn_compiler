# Research: sources/linux/fs/jfs/file.c

## Purpose
This file provides regular-file VFS operations for JFS, including fsync, open/release allocation-group tracking, setattr/truncate handling, file attribute hooks, xattr listing, ACL hooks, ioctl dispatch, and generic read/write/mmap integration.

## Important APIs/Data Structures
Important functions are `jfs_fsync`, `jfs_setattr`, and the local `jfs_open`/`jfs_release`. Exported operation tables are `jfs_file_inode_operations` and `jfs_file_operations`. The file uses `struct jfs_inode_info`, `struct bmap`, inode state flags, quota operations, and the `active_ag` counter scheme.

## Control Flow
`jfs_fsync` writes dirty file data, locks the inode, flushes the journal when no relevant inode metadata is dirty, otherwise commits the inode synchronously and maps commit failure to `-EIO`. `jfs_open` rejects negative regular-file sizes, initializes quotas, and for empty writable regular files marks the inode's current allocation group active to reduce append fragmentation. `jfs_release` clears that active allocation group. `jfs_setattr` validates changes, initializes/transfers quotas, handles size changes with direct-I/O wait plus truncate, copies attributes, marks the inode dirty, and updates ACLs after mode changes.

## Dependencies
The file depends on quota APIs, generic VFS file helpers, JFS allocation map definitions (`BLKTOAG`), transaction/inode helpers, xattr list support, ACL support under config, and debug macros.

## Integration Points
`inode.c` assigns these operation tables to regular files and special inodes. `jfs_file_operations.unlocked_ioctl` calls into `jfs_ioctl`. Allocation group activity recorded here is consumed by `jfs_dmap.c` allocation policy through `db_active`. `jfs_setattr` triggers `jfs_truncate` from `inode.c`.

## Risks
Fragmentation avoidance depends on correct `active_ag` reference counting across open/release/evict paths. `jfs_setattr` must sequence quota transfer, size validation, page-cache truncation, and metadata dirtying correctly. `jfs_fsync` depends on inode dirty-state tests matching JFS commit flags; otherwise metadata or journal flushes could be skipped.

## Test/Build Signals
Tests should cover fsync for data-only and metadata-dirty cases, writable empty-file open/release active AG accounting, truncate grow/shrink paths, quota transfer failures, chmod with POSIX ACL enabled, fileattr get/set calls, and FITRIM ioctl dispatch through regular file operations.
