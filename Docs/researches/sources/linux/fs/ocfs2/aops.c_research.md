# Research: sources/linux/fs/ocfs2/aops.c

## Purpose
This file implements OCFS2 address-space operations for cached reads, buffered writes, mmap writes, block mapping, writeback, and direct I/O. It bridges Linux page-cache helpers with OCFS2 extent mapping, cluster locking, journaling, inline data, sparse/nonsparse allocation, unwritten extents, refcount copy-on-write, quota accounting, and direct-I/O completion cleanup.

## Important APIs and Data Structures
The exported operations are collected in `ocfs2_aops`, with handlers for `read_folio`, `readahead`, `writepages`, `write_begin`, `write_end`, `bmap`, `direct_IO`, folio invalidation/release/migration, and partial-uptodate checks. Public helpers include `ocfs2_get_block()`, `ocfs2_map_folio_blocks()`, `walk_page_buffers()`, `ocfs2_write_begin_nolock()`, `ocfs2_write_end_nolock()`, `ocfs2_read_inline_data()`, `ocfs2_size_fits_inline_data()`, and `ocfs2_unlock_and_free_folios()`.

The core write state is `struct ocfs2_write_ctxt`, which records logical cluster range, write type, per-cluster descriptors, target folio boundaries, journal handle, dinode buffer, cached deallocation state, and unwritten-extents being handled by direct I/O. `struct ocfs2_write_cluster_desc` describes one cluster's logical position, physical cluster, allocation status, unwritten-clearing need, and zeroing need. `struct ocfs2_unwritten_extent` tracks direct-I/O-owned unwritten extents across begin/end. `struct ocfs2_dio_write_ctxt` carries direct-I/O zeroing/orphan state through buffer-head private data.

## Control Flow
Reads take the inode metadata lock with the target folio, acquire `ip_alloc_sem` for extent stability, handle inline data directly from the dinode, and otherwise call `block_read_full_folio()` through `ocfs2_get_block()`. Readahead uses a nonblocking inode lock and `mpage_readahead()` only when extent data is stable and the range is within file size.

`ocfs2_get_block()` maps logical blocks through the extent map, treats unwritten extents as holes for zeroing, handles symlink data specially, tags new buffers when extending past EOF, and protects nonsparse files from unexpected holes. Buffered writes enter through `ocfs2_write_begin()`, which locks the inode and allocation semaphore, then delegates to `ocfs2_write_begin_nolock()`. The nolock path builds a write context, tries inline data, zero-extends or nonsparse-extends as needed, performs refcount CoW, populates cluster descriptors, locks allocators, starts a transaction, grabs target/adjacent folios, adds extents or marks unwritten extents written, maps folio buffers, and returns the write context as `fsdata`.

`ocfs2_write_end_nolock()` journals the dinode, copies inline data or commits buffer writes over computed target ranges, updates size/timestamps/block counts for non-direct writes, dirties the dinode buffer, unlocks folios before deallocation cleanup, commits the transaction, and frees the context. Direct writes use `ocfs2_dio_wr_get_block()` to allocate/map clusters and possibly add the inode to the orphan directory before extending beyond EOF; `ocfs2_dio_end_io_write()` later marks accumulated unwritten extents written, updates i_size, removes the orphan entry, and frees direct-I/O context.

## Dependencies
The file depends on Linux buffer-head, folio/page-cache, mpage, direct-I/O, quota, block device, and journal APIs. OCFS2 dependencies include inode locks and allocation semaphores, extent mapping and allocation, inline-data conversion, truncate-log freeing, refcount-tree CoW, journaling helpers, local allocation reservations, deallocation contexts, symlink helpers, system-file handling, and trace/masklog instrumentation.

## Integration Points
VFS and MM call the `ocfs2_aops` table for page-cache and direct-I/O behavior. `file.c` and mmap/page-fault paths use the nolock begin/end helpers and `ocfs2_iocb` lock-state convention declared in `aops.h`. Extent allocation integrates with `alloc.c`, `suballoc.c`, `extent_map.c`, and `refcounttree.c`; journaling integrates with `journal.c`; metadata buffer reading/writing integrates with `buffer_head_io.c`.

## Risks
The write path has many coupled invariants: inode lock ordering, `ip_alloc_sem` mode, transaction lifetime, quota rollback, folio locking, unwritten extent state, orphan cleanup, and direct-I/O completion must agree. Partial write failures must zero newly allocated buffers to avoid stale data exposure. Direct I/O stores context in `bh->b_private`, so completion and allocation paths must preserve that ownership. Refcounted extents must be CoW before mapping, and unwritten extents must not be cleared by the wrong writer.

## Test and Build Signals
Build coverage requires OCFS2, JBD2, quota, buffer-head, direct-I/O, and MM folio APIs. Runtime signals include successful inline-data read/write conversion, sparse and nonsparse extending writes, mmap page faults, direct writes past EOF with orphan cleanup, unwritten extent conversion, refcount CoW writes, read/readahead after remote truncation, and error-path tests for ENOSPC, EIO, partial copies, and direct-I/O completion failures.
