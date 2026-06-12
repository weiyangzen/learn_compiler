# Research: sources/linux/fs/iomap/bio.c

## Purpose
This file provides bio-backed read helpers for iomap buffered I/O. It builds and submits read bios, completes folio read ranges, handles integrity metadata, defers failed buffered-read completion to a workqueue, and exports the default `iomap_read_ops`.

## Important APIs/Data Structures
- `iomap_bio_read_folio_range()` appends a folio range to the current read bio or allocates/submits a new bio when contiguity, size, or vector constraints require it.
- `iomap_bio_read_ops` supplies the default `.read_folio_range` and `.submit_read` callbacks for iomap buffered reads.
- `iomap_finish_ioend_buffered_read()` completes all folios in an `iomap_ioend`-embedded bio and returns the folio count.
- `iomap_bio_read_folio_range_sync()` performs a one-bvec synchronous read into a folio range for write-begin read-before-write paths.
- `failed_read_lock`, `failed_read_list`, and `failed_read_work` defer error completions out of bio end-io context.

## Control Flow
Asynchronous reads accumulate folio segments in `ctx->read_ctx`. `iomap_bio_read_folio_range()` reuses the current bio when it ends at the next iomap sector, remains under the iomap maximum bio size, and can accept the folio segment. Otherwise `iomap_read_alloc_bio()` submits the existing bio through `ctx->ops->submit_read()`, allocates a new read bio from either the filesystem-provided bioset or `fs_bio_set`, sets readahead flags when appropriate, computes the starting sector, attaches `iomap_read_end_io`, and adds the folio segment.

Successful bio completion calls `__iomap_read_end_io()`, which iterates every folio segment in the bio, calls `iomap_finish_folio_read()` for the completed range, frees integrity metadata if present, and drops the bio. Failed completions are placed on `failed_read_list` and processed by `iomap_fail_reads()` workqueue context so filesystem error reporting does not nest problematic inode-lock acquisitions in end-io context.

Synchronous read-before-write initializes a stack bio and bvec, submits with `submit_bio_wait()`, verifies integrity metadata when present, frees integrity state, and returns the block-layer or integrity verification error.

## Dependencies
The file depends on iomap iterator state, `struct iomap_read_folio_ctx`, `struct iomap_ioend`, bio allocation/submission APIs, folio iteration over bios, block integrity helpers, workqueues, spinlocks, page-cache mapping GFP constraints, and `iomap_finish_folio_read()` from `buffered-io.c`.

## Integration Points
`buffered-io.c` uses `iomap_bio_read_ops` for normal readpage/readahead and `iomap_bio_read_folio_range_sync()` for synchronous read-before-write when filesystems do not provide custom read hooks. Filesystems can override the bioset or submit/read callbacks through `iomap_read_folio_ctx` while still using these helpers.

## Risks
The failed-read workqueue exists to avoid lock recursion in error reporting; completing failed bios directly in end-io context can deadlock or violate locking assumptions. Bio reuse depends on exact sector contiguity and max-size accounting. Readahead allocations use retry-suppressed GFP flags and must fall back to a one-page bio. Integrity allocation/free/verify paths must match the `IOMAP_F_INTEGRITY` flag or metadata can leak or go unchecked.

## Test/Build Signals
Build coverage requires `CONFIG_FS_IOMAP` with `CONFIG_BLOCK`, because this file is block-conditional in Kbuild. Runtime signals include buffered reads across contiguous and non-contiguous extents, readahead submission, forced bio allocation fallback, injected read errors verifying deferred completion and `fserror` reporting, integrity-enabled reads, and synchronous read-before-write success/failure behavior.
