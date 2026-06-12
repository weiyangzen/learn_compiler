# Research: sources/linux/fs/nilfs2/gcinode.c

## Purpose
`gcinode.c` implements dummy inodes used by NILFS garbage collection to cache source data and B-tree node blocks before they are copied into a new log.

## Important APIs/data structures
- `nilfs_gccache_submit_read_data()` registers and submits a data-block read into a GC inode page cache.
- `nilfs_gccache_submit_read_node()` reads a B-tree node into the associated btnode cache.
- `nilfs_gccache_wait_and_mark_dirty()` waits for GC reads, validates data/node buffers, and marks them dirty for rewriting.
- `nilfs_init_gcinode()` initializes a GC inode and attaches a B-tree node cache.
- `nilfs_remove_all_gcinodes()` drains the filesystem GC inode list.

## Control flow
GC data reads grab buffers by dummy offset, optionally translate virtual block numbers through DAT, map to the physical source block, submit read I/O, and restore `b_blocknr` to the virtual number when present. Node reads delegate to `nilfs_btnode_submit_block()` on the associated node-cache inode. After all reads are submitted, buffers are waited on, checked for I/O success, verified as B-tree nodes when flagged, marked dirty, and later released. Cleanup truncates data and node-cache pages and drops inode references from `ns_gc_inodes`.

## Dependencies
The file depends on DAT translation, btnode cache reads, B-tree node validation, NILFS page/buffer flags, inode initialization from `inode.c`, and metadata/bmap GC initialization.

## Integration points
`ioctl.c` uses these helpers during `NILFS_IOCTL_CLEAN_SEGMENTS` to stage cleaner-selected live blocks. Segment cleaner code then rewrites dirty GC buffers and updates DAT through bmap assignment.

## Risks
GC buffers must not conflict on `b_assoc_buffers`; conflicts are treated as `-EEXIST` by ioctl code. Node validation failures clear uptodate state and abort movement. The dummy inode list is serialized by GC-running state in `ioctl.c`, so concurrent cleaner operations must remain excluded.

## Test/build signals
Runtime coverage should include cleaner movement of data blocks and B-tree node blocks, invalid virtual block handling, duplicate-buffer conflict detection, and cleanup after failed cleaner preparation.
