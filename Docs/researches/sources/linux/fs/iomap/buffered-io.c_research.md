# Research: sources/linux/fs/iomap/buffered-io.c

## Purpose
This file implements iomap's buffered I/O library: per-block folio state, buffered reads and readahead, write begin/end, buffered write iteration, delalloc reservation cleanup, unshare, zero/truncate-page helpers, mmap page-mkwrite, and writeback for filesystems using iomap extent mapping.

## Important APIs/Data Structures
- `struct iomap_folio_state` tracks per-block uptodate bits, per-block dirty bits, pending read byte counts, and pending writeback byte counts for folios larger than filesystem blocks.
- Read exports include `iomap_read_folio()`, `iomap_readahead()`, `iomap_finish_folio_read()`, and `iomap_is_partially_uptodate()`.
- Folio lifecycle exports include `iomap_get_folio()`, `iomap_release_folio()`, `iomap_invalidate_folio()`, and `iomap_dirty_folio()`.
- Write exports include `iomap_file_buffered_write()`, `iomap_file_unshare()`, `iomap_zero_range()`, `iomap_truncate_page()`, and `iomap_page_mkwrite()`.
- Writeback exports include `iomap_finish_folio_write()`, `iomap_writeback_folio()`, `iomap_writepages()`, `iomap_write_delalloc_release()`, and `iomap_fill_dirty_folios()`.
- Callback structures from iomap include `struct iomap_ops`, `struct iomap_write_ops`, `struct iomap_read_ops`, and `struct iomap_writepage_ctx`.

## Control Flow
Per-folio state is allocated only when a folio spans multiple filesystem blocks. The first half of its bitmap tracks uptodate blocks and the second half tracks dirty blocks. Helpers set, clear, and scan those ranges so partial-block folios can avoid rereading valid data and can write back only dirty ranges.

Read paths create an `iomap_iter` over the folio or readahead range. Inline extents are copied directly into the folio and the rest is zeroed. For mapped extents, `iomap_adjust_read_range()` skips already uptodate blocks and trims around EOF, holes/new extents are zeroed, and mapped ranges are submitted through the supplied read ops. `iomap_read_init()` and `iomap_read_end()` calibrate pending-byte accounting so completion can end the folio read exactly once whether I/O completed synchronously, asynchronously, or not at all.

Buffered writes call `iomap_file_buffered_write()`, which iterates mappings and delegates chunks to `iomap_write_iter()`. Each chunk throttles dirty pages, faults in source user pages, obtains a locked folio, validates stale iomaps when the filesystem provides a validator, reads or zeroes unwritten portions through `__iomap_write_begin()`, copies user data atomically, marks uptodate/dirty ranges in `iomap_write_end()`, updates in-memory `i_size`, and advances the iterator. Short copies can shrink the working chunk and retry; failed writes truncate newly allocated cache beyond EOF.

Zeroing, unshare, and page-mkwrite reuse write-begin/write-end mechanics. Zero range skips holes/unwritten extents when possible but flushes dirty unwritten mappings before marking the iomap stale. Delalloc release scans page-cache data ranges under `invalidate_lock`, preserves delalloc only over dirty folio/block ranges, and calls the filesystem punch callback for clean ranges. Writeback starts writeback early, handles EOF zeroing/skipping, scans dirty ranges, invokes filesystem `writeback_range`, clears per-block dirty state, records mapping errors, and submits any accumulated writeback context at the end of `iomap_writepages()`.

## Dependencies
The file depends on iomap iterator APIs, page cache and folio APIs, writeback iteration, dirty throttling, block-buffer fallback via `__block_write_begin_int()` and `block_write_end()`, synchronous bio read helper from `bio.c`, mapping seek-hole/data, filemap writeback and invalidation, fserror reporting, tracepoints, migrate/swap headers, and VFS inode size/time/page-mkwrite helpers.

## Integration Points
Filesystems such as XFS and other iomap users call these helpers from address-space operations, buffered write paths, truncate/zero/unshare operations, mmap fault handlers, and writeback implementations. Filesystems supply `iomap_ops` to map file offsets to extents and optional `iomap_write_ops`/`iomap_read_ops` hooks for custom folio acquisition, validation, read submission, and writeback.

## Risks
Partial folio state is correctness-critical; losing `iomap_folio_state` while dirty can lose per-block dirty knowledge. Read completion uses XOR-style `folio_end_read()` semantics, so `iomap_set_range_uptodate()` must avoid marking the full folio uptodate while async read bytes are pending. Stale iomaps can corrupt data if extent state changed after lookup; validation and `IOMAP_F_STALE` retries are required. Delalloc cleanup must run under `invalidate_lock` or page faults can dirty pages after reservations are punched. EOF handling must zero mapped tail bytes on every writeback. Nowait paths must return `-EAGAIN` instead of blocking on folio-state allocation or read-before-write.

## Test/Build Signals
Build signals require `CONFIG_FS_IOMAP`; buffer-head fallback and bio sync reads require the corresponding block support. Runtime tests should cover reads of holes, mapped extents, inline data, EOF-straddling folios, readahead batches, partial-block uptodate checks, buffered writes with short copies, nowait writes, stale iomap retry, delalloc punch after short writes, zero range over holes/unwritten/dirty mappings, truncate-page tail zeroing, mmap page-mkwrite, writeback of multi-block folios, writeback beyond EOF, and injected read/write errors reaching `mapping_set_error()` and fserror reporting.
