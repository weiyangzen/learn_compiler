# Research: sources/linux/fs/hfs/inode.c

## Purpose
Implements HFS inode lifecycle, address-space operations, file operations, fork serialization, resource-fork pseudo-lookup, setattr, truncate integration, and fsync.

## Important APIs/Data Structures
Exports `hfs_aops`, `hfs_btree_aops`, `hfs_write_begin()`, `hfs_new_inode()`, `hfs_delete_inode()`, `hfs_inode_read_fork()`, `hfs_iget()`, `hfs_inode_write_fork()`, `hfs_write_inode()`, `hfs_evict_inode()`, and `hfs_inode_setattr()`. Uses `struct hfs_inode_info`, `struct hfs_iget_data`, VFS file/inode operation tables, and HFS catalog records.

## Control Flow
Read/write paths call generic block helpers with `hfs_get_block()`. New inodes assign CNIDs from `next_id`, initialize mode, counts, extents, operation tables, and dirty MDB state. `hfs_iget()` uses catalog records to fill existing inodes. Writeback flushes dirty extents, writes B-tree headers for special files, or updates catalog file/folder records. File lookup exposes a synthetic `rsrc` child for resource forks. Release truncates on last close.

## Dependencies
Depends on catalog key helpers, extent block mapping/truncation, B-tree writeback, MDB dirty scheduling, VFS page-cache and direct-I/O helpers, credentials, xattr handlers, and HFS superblock counters.

## Integration Points
Called by directory operations, superblock root lookup, B-tree opening, writeback, and generic file I/O. It binds HFS-specific inode state to Linux VFS methods.

## Risks
CNID/file/folder counters are range-checked but must remain synchronized with catalog mutations. Resource fork pseudo-inodes share catalog records with data-fork inodes. Permission mapping is lossy because classic HFS only tracks limited writability/lock bits.

## Test/Build Signals
Signals include file read/write, direct I/O failure cleanup, chmod/chown behavior under mount options, resource fork access through `rsrc`, fsync, and clean catalog/extents after inode eviction.
