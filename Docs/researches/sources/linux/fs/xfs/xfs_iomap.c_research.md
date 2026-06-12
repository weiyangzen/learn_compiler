# Research: sources/linux/fs/xfs/xfs_iomap.c

## Purpose
This file implements XFS integration with the Linux iomap layer for read, write, direct I/O, buffered I/O, DAX, xattrs, seek/data-hole reporting, atomic writes, zoned realtime writes, delayed allocation, unwritten extent conversion, zeroing, and truncate-page operations.

## Important APIs and Data Structures
Exported functions and operation tables include `xfs_iomap_inode_sequence`, `xfs_bmbt_to_iomap`, `xfs_iomap_write_direct`, `xfs_iomap_write_unwritten`, `xfs_iomap_eof_align_last_fsb`, `xfs_zero_range`, `xfs_truncate_page`, `xfs_iomap_write_ops`, `xfs_direct_write_iomap_ops`, `xfs_zoned_direct_write_iomap_ops`, `xfs_atomic_write_cow_iomap_ops`, `xfs_dax_write_iomap_ops`, `xfs_buffered_write_iomap_ops`, `xfs_read_iomap_ops`, `xfs_seek_iomap_ops`, and `xfs_xattr_iomap_ops`. Core structures include `struct iomap`, `struct xfs_bmbt_irec`, `struct xfs_iext_cursor`, `struct xfs_ifork`, `struct xfs_trans`, and `struct xfs_zone_alloc_ctx`.

## Control Flow
Iomap begin handlers convert byte ranges to filesystem blocks, lock inode extent maps, read or allocate mappings, handle COW fork lookups, and return `struct iomap` records through `xfs_bmbt_to_iomap`. Direct writes allocate real or unwritten extents when needed, enforce NOWAIT and overwrite-only constraints, and validate hardware atomic-write alignment. Buffered writes prefer delayed allocation unless extent-size hints force direct allocation; they reserve quota/free blocks, insert delalloc extents, use COW fork mappings for reflink or always-COW files, and punch failed new delalloc ranges in `iomap_end`. Read, seek, and xattr handlers report existing mappings or holes. Zeroing and truncation delegate to DAX or buffered iomap helpers.

## Dependencies
The file depends on iomap core APIs, XFS bmap and extent list manipulation, quota reservation, transaction allocation, reflink/COW helpers, inode locks, delayed allocation accounting, realtime and zoned allocation helpers, block device/DAX targets, error tags, health marking, tracepoints, and page cache helpers for dirty folio and writeback coordination.

## Integration Points
The operation tables are consumed by XFS file I/O, fiemap, DAX, truncate, zero range, writeback-adjacent paths, and xattr mapping callers. `xfs_iops.c` uses read and xattr iomap ops for fiemap and uses zero/truncate helpers during size changes. The write ops validity callback lets iomap revalidate cached mappings against XFS fork sequence counters.

## Risks
This file coordinates multiple concurrency domains: inode locks, page cache invalidation, COW fork state, delayed allocation accounting, quota, and transactions. Risks include stale iomap reuse, incorrect block-zero exposure, failed delalloc cleanup, COW/data fork overlap during zeroing, NOWAIT returning partial mappings, atomic write mis-advertisement, and zoned writes consuming reservations incorrectly. Corrupt block zero mappings are treated as filesystem corruption and mark the data fork sick.

## Test and Build Signals
Build signals include successful compilation with iomap, reflink, DAX, quota, realtime, and zoned configuration combinations. Runtime signals include xfstests for buffered and direct writes, DAX writes, reflink COW, unwritten extent conversion, fallocate/zero/truncate, seek holes/data, xattr fiemap, atomic write paths, ENOSPC/EDQUOT delalloc cleanup, and NOWAIT behavior.
