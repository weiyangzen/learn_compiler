# Research: sources/linux/fs/ext4/page-io.c

## Purpose

`page-io.c` implements ext4 buffered writeback bio submission and completion handling. It converts dirty folio buffers into write bios, manages encryption bounce pages, tracks writeback completion with `ext4_io_end_t`, and performs or defers unwritten-extent conversion after I/O completes.

The file is a core part of ext4's write path because it connects page-cache writeback, buffer heads, block-layer bios, JBD2 reserved handles, and ext4 unwritten extent state.

## Important APIs and Data Structures

- `ext4_init_pageio()` and `ext4_exit_pageio()` create and destroy slab caches for `ext4_io_end` and `ext4_io_end_vec`.
- `ext4_init_io_end()`, `ext4_get_io_end()`, `ext4_put_io_end()`, and `ext4_put_io_end_defer()` manage `ext4_io_end_t` lifetime.
- `ext4_alloc_io_end_vec()` and `ext4_last_io_end_vec()` manage lists of unwritten conversion ranges.
- `ext4_bio_write_folio()` prepares one dirty folio for writeback and appends eligible buffers to the current bio.
- `ext4_io_submit_init()` and `ext4_io_submit()` initialize and submit batched write bios.
- `ext4_end_bio()` handles write bio completion.
- `ext4_end_io_rsv_work()` flushes deferred completion work from the per-inode reserved conversion list.

## Control Flow

Writeback setup enters `ext4_bio_write_folio()` with a locked, non-writeback folio. It zeros bytes beyond valid file length, scans buffer heads, clears dirty bits for blocks that will be submitted, marks them `async_write`, and redirties the folio when buffers cannot yet be written because of delayed, unmapped, unwritten, or journal-dirty state.

If there is nothing to submit, the function cycles the folio through writeback state to keep xarray tags consistent. Otherwise, encrypted files may require `fscrypt_encrypt_pagecache_blocks()` to create a bounce folio. The function starts folio writeback and passes each async-write buffer to `io_submit_add_bh()`, which either appends to the current bio or submits and allocates a new one when physical contiguity or crypto mergeability breaks.

`ext4_io_submit()` marks synchronous writeback bios with `REQ_SYNC` and submits through `blk_crypto_submit_bio()`. Each bio completion runs `ext4_end_bio()`, which records I/O errors in the inode mapping and `io_end` flags. If completion must be deferred, the bio is linked to the `io_end` atomically and work is queued; otherwise, the `io_end` reference is dropped and `ext4_finish_bio()` completes folio buffer writeback directly.

Deferred completion exists for successful unwritten extent conversion and for DATA_ERR_ABORT error handling. `ext4_end_io_end()` either aborts or frees the reserved journal handle on failure, or calls `ext4_convert_unwritten_io_end_vec()` on success. It then clears the unwritten flag and releases all associated bios and vectors.

## Dependencies

This file depends on Linux block-layer bio APIs, buffer heads, writeback control, folios, blk-crypto, fscrypt bounce-page helpers, workqueues, and JBD2 handles. Ext4-specific dependencies include `ext4_convert_unwritten_io_end_vec()`, `ext4_clear_io_unwritten_flag()`, ext4 mount options, inode completed-I/O lists, and emergency/error state helpers.

The implementation expects `ext4_io_end_t`, `ext4_io_submit`, and `ext4_io_end_vec` definitions from ext4 headers and uses per-inode fields such as `i_completed_io_lock`, `i_rsv_conversion_list`, and `i_rsv_conversion_work`.

## Integration Points

The writeback path calls `ext4_bio_write_folio()` while walking dirty folios. `ext4_io_submit` batches state is shared across folios so adjacent buffers can be merged into larger bios.

Unwritten extent conversion integrates with delayed allocation and direct/buffered write paths that create unwritten extents. Completion may run directly or on `sbi->rsv_conversion_wq` depending on whether conversion or journal abort work is needed.

Error propagation integrates with the address-space error state via `mapping_set_error()`, with buffer-head error bits, and with the `DATA_ERR_ABORT` mount option that can abort the journal after write I/O failure.

Encryption integrates through fscrypt bio contexts and bounce folios. Completion must free bounce pages only after all buffers in the original folio are no longer under I/O.

## Risks

Folio writeback completion is race-prone. `ext4_finish_bio()` checks and clears buffer async-write bits under `b_uptodate_lock` so one bio cannot end folio writeback while another buffer in the same folio remains under I/O.

Deferred completion lifetime is subtle because multiple bios can complete concurrently against one `io_end`. The code uses reference counts and atomic bio-list linking with `xchg()`.

Unwritten extent conversion must not happen after failed data writeback, or stale data could become visible. The failure path explicitly avoids conversion and can abort the journal depending on mount options.

Encryption bounce-page allocation uses different GFP modes depending on whether a bio already exists, with retry behavior to avoid deadlocks. Changes here can affect writeback progress under memory pressure.

## Test and Build Signals

Build signals include ext4 with fscrypt, blk-crypto, delayed allocation, and unwritten extents enabled. Runtime tests should include buffered writeback to mapped, delayed, and unwritten extents; encrypted file writes; sync writeback; write I/O error injection; and journal abort behavior under `data_err=abort`.

Good signals include clean folio writeback completion, correct address-space error reporting, no leaked bios or `io_end` objects under kmemleak-style checks, successful unwritten-to-written conversion after writeback, and no lockdep warnings around completed-I/O list processing.
