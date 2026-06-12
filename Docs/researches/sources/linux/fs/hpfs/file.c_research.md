# Research: sources/linux/fs/hpfs/file.c

## Purpose
This file implements HPFS regular-file VFS and address-space operations, including block mapping, buffered I/O, truncation, fsync, and fiemap.

## Important APIs and Data Structures
`hpfs_file_ops`, `hpfs_file_iops`, and `hpfs_aops` expose regular-file behavior. Important helpers include `hpfs_bmap()`, `hpfs_truncate()`, `hpfs_get_block()`, `hpfs_iomap_begin()`, `hpfs_file_fsync()`, and write failure recovery helpers. The inode extent cache fields `i_file_sec`, `i_disk_sec`, and `i_n_secs` reduce repeated B+ tree lookups.

## Control Flow
Reads and readahead go through mpage helpers and `hpfs_get_block()`. Block mapping first checks the cached extent, then maps the fnode B+ tree. Writes use `cont_write_begin()` and append-only block creation: if the requested block is exactly at `mmu_private`, `hpfs_add_sector_to_btree()` adds a sector and advances block accounting. Truncation shrinks the B+ tree and persists inode metadata. Fiemap uses iomap for read-only extent reporting.

## Dependencies
The file depends on anode B+ tree helpers, hotfix remapping, mpage, iomap, buffer-head block mapping, HPFS inode metadata, and the global lock.

## Integration Points
`dir.c` and `namei.c` assign these operation tables to regular file inodes. `inode.c` calls `hpfs_truncate()` through setattr and eviction paths. File release writes dirty inode metadata accumulated during buffered writes.

## Risks
The create path only supports appending at the current file end; unexpected block creation positions trigger a BUG path. Hotfixes can split otherwise contiguous extents. Failed writes beyond EOF must truncate page cache and allocation back to the inode size. HPFS disallows file extension through setattr in `inode.c`.

## Test and Build Signals
Runtime signals include sequential and random reads, appending writes, fsync flushing the block device, fiemap output, truncation to smaller sizes, failed write rollback, and hotfix-aware bmap behavior.
