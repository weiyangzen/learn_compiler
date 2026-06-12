# Research: sources/linux/fs/xfs/xfs_iomap.h

## Purpose
This header declares XFS iomap helpers and operation tables used by file I/O, fiemap, zeroing, truncation, DAX, and xattr mapping code.

## Important APIs and Data Structures
Declared APIs include `xfs_iomap_write_direct`, `xfs_iomap_write_unwritten`, `xfs_iomap_eof_align_last_fsb`, `xfs_iomap_inode_sequence`, `xfs_bmbt_to_iomap`, `xfs_zero_range`, and `xfs_truncate_page`. It also defines `xfs_aligned_fsb_count` and declares the iomap operation tables for buffered writes, direct writes, zoned direct writes, reads, seeks, xattrs, DAX writes, atomic COW writes, and iomap write validation.

## Control Flow
The header has one inline helper: `xfs_aligned_fsb_count` expands a block count so a range covers an extent-size alignment boundary. The rest of the file exposes function and operation-table contracts implemented in `xfs_iomap.c`.

## Dependencies
The header depends on `<linux/iomap.h>` and XFS scalar types such as `xfs_fileoff_t`, `xfs_filblks_t`, and `xfs_extlen_t`. It forward declares `struct xfs_inode`, `struct xfs_bmbt_irec`, and `struct xfs_zone_alloc_ctx`.

## Integration Points
`xfs_iops.c` calls `xfs_zero_range`, `xfs_truncate_page`, and fiemap-related iomap operation tables. XFS file I/O paths use the declared iomap ops for read, buffered write, direct write, DAX, zoned, and atomic write operations. Mapping conversion helpers are shared with allocation and completion paths.

## Risks
The declarations must remain synchronized with `xfs_iomap.c`, especially operation tables that may be conditionally compiled by realtime or DAX support. The alignment helper is used for reservation sizing; incorrect arithmetic would under-reserve or over-reserve blocks around extent-size hints.

## Test and Build Signals
Build signals include successful compilation of XFS file I/O and inode operation code against these declarations. Runtime signals are indirect through iomap read/write, zero, truncate, fiemap, xattr, direct I/O, DAX, and atomic write tests.
