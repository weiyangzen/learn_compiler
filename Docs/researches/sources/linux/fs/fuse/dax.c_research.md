# Research: sources/linux/fs/fuse/dax.c

## Purpose
`dax.c` implements FUSE DAX support, mainly for virtio-fs direct host memory access. It maps file offsets to offsets in a DAX window, provides iomap operations for read/write/fault paths, and reclaims scarce DAX window ranges.

## Important APIs and Data Structures
`struct fuse_dax_mapping` represents one DAX window range and its file interval. `struct fuse_inode_dax` owns a per-inode interval tree protected by an rwsem. `struct fuse_conn_dax` owns the DAX device, free and busy range lists, reclaim work, and waitqueue. External APIs include `fuse_dax_read_iter()`, `fuse_dax_write_iter()`, `fuse_dax_mmap()`, `fuse_dax_inode_cleanup()`, `fuse_dax_conn_alloc()`, `fuse_dax_conn_free()`, `fuse_dax_inode_alloc()`, `fuse_dax_inode_init()`, `fuse_dax_dontcache()`, `fuse_dax_check_alignment()`, and `fuse_dax_cancel_work()`.

## Control Flow
Connection allocation initializes fixed-size DAX ranges based on `dax_direct_access()`. I/O enters `fuse_iomap_begin()`, which looks up an existing interval, upgrades read-only mappings for writes, creates a new mapping by sending `FUSE_SETUPMAPPING`, or returns a hole past EOF. `fuse_iomap_end()` drops mapping references. Reads and non-extending writes use `dax_iomap_rw()`, while extending writes fall back to FUSE direct I/O to keep size updates safe. Faults use `dax_iomap_fault()` under shared invalidate locking and retry when no range is available. Reclaim writes back and invalidates page cache, breaks layouts, sends `FUSE_REMOVEMAPPING`, removes interval tree entries, and returns ranges to the free pool.

## Dependencies
The file depends on DAX, iomap, interval trees, FUSE setup/removemapping protocol messages, page-cache invalidation, writeback, and VFS inode/mapping locks.

## Integration Points
Virtio-fs setup provides the DAX device and mode. FUSE inode initialization sets `S_DAX` and DAX address-space ops when daemon attributes and mount mode allow it. The daemon is involved in every setup and removal of DAX mappings.

## Risks
Lock ordering is the main hazard: invalidate locks, per-inode DAX semaphores, and global DAX range locks interact with fault and reclaim paths. Reclaim must avoid freeing ranges with active references or GUP pins. Extending writes deliberately avoid DAX, and changing that would risk non-atomic size/data updates.

## Test/Build Signals
Signals include builds with `CONFIG_FUSE_DAX`, virtio-fs mounts with DAX modes, mmap fault tests, non-extending and extending writes, truncate/evict cleanup, memory-pressure reclaim, and alignment validation against daemon `map_alignment`.
