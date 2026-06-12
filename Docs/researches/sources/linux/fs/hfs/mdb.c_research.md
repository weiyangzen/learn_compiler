# Research: sources/linux/fs/hfs/mdb.c

## Purpose
Reads, validates, updates, and releases the HFS Master Directory Block (MDB), alternate MDB, allocation bitmap, and mandatory B-trees during mount/unmount.

## Important APIs/Data Structures
`hfs_mdb_get()` builds in-core mount state. `hfs_mdb_commit()` writes dirty MDB, alternate MDB, and volume bitmap fields. `hfs_mdb_close()` marks clean unmount state. `hfs_mdb_put()` releases B-trees, buffers, NLS tables, and bitmap memory. `is_hfs_cnid_counts_valid()` checks counter overflow. Uses `struct hfs_mdb`, `struct hfs_sb_info`, buffer heads, CD-ROM multisession state, and partition offsets.

## Control Flow
Mount sets block size, finds the last CD session or partition, probes the MDB signature, selects an aligned block size, rereads the MDB, loads allocation geometry and mutable counters, optionally reads alternate MDB, loads the volume bitmap, opens extents and catalog trees, and marks writable volumes unclean. Commit copies in-memory counters to the MDB, writes alternate MDB when B-tree forks grow, and flushes bitmap bytes when dirty.

## Dependencies
Uses block-device helpers, CD-ROM TOC APIs, NLS unload, `hfs_part_find()`, `hfs_btree_open/close()`, `hfs_inode_write_fork()`, and `hfs_mark_mdb_dirty()` callers.

## Integration Points
Called from `hfs_fill_super()`, `hfs_put_super()`, `hfs_sync_fs()`, delayed MDB work, and file/fsync paths.

## Risks
Mount can continue without an alternate MDB, reducing redundancy. Dirty bitmap writeback reads blocks before modifying them; I/O errors can leave partial updates. Corrupt CNID counters force read-only but still require fsck for repair.

## Test/Build Signals
Signals include mounting raw disks, partitioned media, and multisession CD images; remounting read-only on unclean or locked volumes; and verifying MDB/bitmap persistence after create/delete operations.
