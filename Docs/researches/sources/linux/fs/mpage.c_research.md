# Research: sources/linux/fs/mpage.c

## Purpose

This file implements generic multipage buffered I/O helpers. It maps file folios to contiguous disk blocks through a filesystem-supplied `get_block_t`, builds BIOs for efficient readahead/readpage and writeback, and falls back to buffer-head based I/O when mappings are non-contiguous or otherwise complex.

## Important APIs and Data Structures

- `mpage_readahead()` builds read BIOs for a readahead window.
- `mpage_read_folio()` reads a single folio through the same mapping logic.
- `__mpage_writepages()` walks dirty folios and writes them, optionally delegating pre-processing to a filesystem callback.
- `struct mpage_readpage_args` carries read-side BIO state, current folio, readahead size, cached block mapping, and the `get_block` callback.
- `struct mpage_data` carries write-side BIO state and the `get_block` callback.
- `do_mpage_readpage()` and `mpage_write_folio()` are the core read and write mappers.
- `mpage_read_end_io()` and `mpage_write_end_io()` complete folio I/O and propagate errors.

## Control Flow

Read flow starts in `mpage_readahead()` or `mpage_read_folio()`. `do_mpage_readpage()` rejects folios that already have buffers, maps blocks through `get_block()`, reuses a cached mapping when possible, detects holes and EOF, verifies contiguous disk layout, allocates or extends a BIO, and submits the BIO when contiguity, boundary flags, holes, or BIO capacity require it. If any unusual condition appears, it submits any pending BIO and calls `block_read_full_folio()`.

Write flow starts in `__mpage_writepages()`, which iterates dirty folios under a block plug. A filesystem-provided `write_folio` callback may fully handle a folio, return an error, or return positive to let mpage handle it. `mpage_write_folio()` either validates existing folio buffers or maps an unbuffered uptodate folio through `get_block(create = 1)`. It requires mapped, uptodate, dirty, contiguous blocks except for EOF tail handling. It zeroes bytes beyond `i_size`, creates or extends a write BIO, cleans buffers only after the folio is successfully added to the BIO, starts writeback, unlocks the folio, and submits at mapping boundaries or partial EOF. Complex cases fall back to `block_write_full_folio()`.

## Dependencies

This file depends on memory-management, folio, block-device, BIO, buffer-head, writeback, backing-device, and internal VFS helpers. It does not know filesystem block trees directly; it depends on the `get_block_t` callback supplied by filesystems such as Minix.

## Integration Points

- Minix `inode.c` uses `mpage_writepages()` from `<linux/mpage.h>` with `minix_get_block()`.
- Other block-based filesystems can use these helpers for address-space operations.
- BIO submission integrates with block-layer end-of-device guarding through `guard_bio_eod()` and writeback accounting through `wbc_*` helpers.
- Fallback paths integrate with classic buffer-head helpers `block_read_full_folio()` and `block_write_full_folio()`.

## Risks

- The fast path intentionally handles only simple contiguous mappings; incorrect acceptance of holes or non-contiguous blocks would corrupt I/O.
- Folio state ordering matters: buffers are cleaned only after `bio_add_folio()` succeeds, and writeback starts before unlock.
- EOF handling must avoid allocating or writing beyond `i_size`, especially for mmap writes into partial final folios.
- Readahead uses `__GFP_NORETRY | __GFP_NOWARN`; allocation failure should degrade to fallback or stop readahead, not become data loss.
- `BH_Boundary` handling exists to preserve efficient I/O ordering around indirect-block reads; ignoring it can cause performance regressions.

## Test and Build Signals

- Build coverage requires current folio, BIO, and writeback APIs.
- Functional tests should cover contiguous files, sparse files, holes at EOF, blocksize smaller than folio size, and filesystems returning `buffer_boundary`.
- Writeback tests should include dirty folios with and without buffer heads, partial final folios, ENOSPC from `get_block()`, and BIO splitting.
- Error injection on BIO completion should verify `mapping_set_error()` and folio completion behavior.
