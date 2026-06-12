# Research: sources/linux/fs/xfs/xfs_aops.c

## Purpose
`xfs_aops.c` implements XFS address-space operations for buffered I/O, DAX writeback, read/readahead, swap activation, writeback mapping, and I/O completion.

## Important APIs/Data Structures
- `struct xfs_writepage_ctx` extends `iomap_writepage_ctx` with data and CoW fork sequence numbers for mapping cache validation.
- `struct xfs_zoned_writepage_ctx` tracks a zoned-write open zone across writeback.
- `xfs_setfilesize` transactionally updates `i_disk_size` after successful append writeback.
- `xfs_end_bio` queues iomap ioends to the inode workqueue; `xfs_end_io` processes and merges completions.
- `xfs_map_blocks` converts delalloc or CoW mappings into iomaps for regular writeback.
- `xfs_zoned_map_blocks` and `xfs_zoned_writeback_submit` handle zoned realtime writeback.
- `xfs_address_space_operations` and `xfs_dax_aops` are the exported VFS operation tables.

## Control Flow
Buffered writeback enters `xfs_vm_writepages`, clears truncation state, chooses zoned or regular iomap writeback ops, and calls `iomap_writepages`. Regular mapping validates cached iomaps with fork sequence numbers, checks the CoW fork first for reflink data, reads data fork extents, converts delalloc through `xfs_bmapi_convert_delalloc`, and hands valid ranges to `iomap_add_to_ioend`. Submission converts shared CoW extents when needed, redirects completion to `xfs_end_bio` when transactions or invalidation are required, and submits through iomap. Completion work merges ioends, handles read completions, commits CoW/unwritten/zoned writes, updates file size for appends, cleans up failed shared writeback, and finishes pages. Read paths use iomap read helpers, with integrity-protected devices using an ioend-backed read submitter.

## Dependencies
This file depends on iomap, bio integrity, XFS bmap/iomap/reflink/zone allocation, transaction reservations, inode cache, errortag testing, realtime group helpers, and VFS address-space operation contracts.

## Integration Points
The operation tables are installed on XFS inodes for normal page-cache and DAX behavior. The writeback code calls into bmap conversion, reflink CoW completion, unwritten extent conversion, zoned allocation, EOF block cleanup, and transaction logging. Swap activation integrates with inodegc flushing and iomap swapfile activation.

## Risks
Writeback is concurrency-sensitive: stale cached iomaps, concurrent CoW fork updates, truncate, direct I/O, and reflink conversions can all invalidate assumptions. Error paths must punch delalloc blocks to avoid stale accounting. Completion may require transactions, so irq-context completion is deferred. This snapshot contains apparent duplicated declarations/lines in `xfs_end_bio`, `xfs_map_blocks`, and `xfs_dax_writepages`, which are direct build risks.

## Test/Build Signals
Coverage should include buffered writes, append file-size updates, unwritten extent conversion, reflink CoW writeback, ENOSPC/writeback error delalloc punching, DAX writeback, swap activation rejection for zoned inodes, integrity-enabled reads, and zoned writeback if configured. A plain compile is an important signal because the visible duplicated lines would be syntax or redefinition failures.
