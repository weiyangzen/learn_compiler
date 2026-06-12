# Research: sources/linux/drivers/md/raid1-10.c

## Purpose

`raid1-10.c` is a shared helper body included by RAID1 and RAID10 implementations. In this subset it is included by `raid1.c` after defining `RAID_1_10_NAME`, so its inline helpers and small functions become part of the RAID1 translation unit. It centralizes resync-page management, write plugging, read-error accounting, bad-block read-range decisions, and small policy helpers common to mirrored RAID personalities.

## Important APIs/Data Structures

- `RESYNC_BLOCK_SIZE` and `RESYNC_PAGES` define the size and page count for each resync request buffer.
- `IO_BLOCKED` and `IO_MADE_GOOD` are sentinel `struct bio *` values stored in per-rdev bio slots to mark blocked reads or successful writes over known bad blocks.
- `BIO_SPECIAL()` identifies sentinel bio values.
- `MAX_PLUG_BIO` limits how many bios are queued into a block plug before forced unplug.
- `struct resync_pages` binds a RAID-private bio object to the pages used by a resync bio.
- `struct raid1_plug_cb` stores pending cloned bios for delayed write submission.
- `resync_alloc_pages()`, `resync_free_pages()`, `resync_get_all_pages()`, `resync_fetch_page()`, and `md_bio_reset_resync_pages()` manage resync page lifetimes and bio vector reconstruction.
- `raid1_submit_write()` submits a cloned write bio to its real `md_rdev`, with special handling for faulty devices and unsupported discard.
- `raid1_add_bio_to_plug()` either submits immediately when no bitmap is enabled or queues writes into a block plug.
- `check_decay_read_errors()` and `exceed_read_errors()` implement per-device read-error decay and failure thresholding.
- `raid1_check_read_range()`, `raid1_should_read_first()`, and `raid1_should_handle_error()` support read balancing and retry policy.

## Control Flow

For resync, callers allocate a `struct resync_pages` array and attach each element to a bio's `bi_private`. The first bio may own real pages while later bios can reference the same pages unless user-requested check/repair needs separate page sets. Before reuse after `bio_reset()`, `md_bio_reset_resync_pages()` repopulates the bio vector from the saved pages.

For writes, RAID1 creates per-mirror cloned bios whose `bi_bdev` is temporarily used to hold the target `md_rdev`. `raid1_add_bio_to_plug()` submits directly if bitmap write ordering is unnecessary. With bitmap support, it uses `blk_check_plugged()` and `raid1_plug_cb` to accumulate pending bios; a full plug or later unplug callback flushes them through `raid1_submit_write()`.

For read errors, `exceed_read_errors()` first calls `check_decay_read_errors()` so historical errors lose weight over time, then increments the counter and calls `md_error()` if the threshold is exceeded. `raid1_should_handle_error()` filters out read-ahead, nowait, and invalid-request failures so those do not become bad-block records or device failures.

For read range selection, `raid1_check_read_range()` returns how much of a requested range is readable before a bad block or updates the caller's length to skip over leading bad blocks. Higher-level RAID1 read balancing uses this to avoid splitting unless necessary.

## Dependencies

This file is not a standalone compilation unit in this subset; it relies on the includer to provide MD, bio, block, bitmap, and RAID personality context. It uses `RAID_1_10_NAME` in log messages, expects `struct mddev`, `struct md_rdev`, `struct bio`, bitmap operations, bad-block helpers, block plug APIs, and page allocation helpers to be visible.

## Integration Points

- `raid1.c` includes this file with `RAID_1_10_NAME "raid1"`, making the helpers private to the RAID1 object file.
- `r1buf_pool_alloc()` and `r1buf_pool_free()` in `raid1.c` pair with these helpers for resync buffer lifetime.
- `raid1_write_request()` uses `raid1_add_bio_to_plug()` and `raid1_submit_write()` to submit lower-device writes.
- `read_balance()`, `fix_read_error()`, and sync paths use the bad-block and read-error helpers to choose mirrors and decide whether failures should be retried, corrected, or escalated.
- Bitmap operations integrate through `raid1_prepare_flush_writes()` and write plugging to maintain bitmap-before-data ordering.

## Risks

- The file is included textually, so symbol visibility, macro definitions, and type availability depend on includer ordering.
- Sentinel bio pointer values require all users to call `BIO_SPECIAL()` or compare explicitly before treating a slot as a real bio.
- `bio->bi_bdev` is temporarily cast to an `md_rdev *` before final submission; misuse before `raid1_submit_write()` would be type-unsafe.
- Resync page sharing depends on page reference counts being balanced across all bios.
- Write plugging is coupled to bitmap state; deadlocks are possible if bitmap unplug ordering regresses, which is why `raid1_prepare_flush_writes()` treats `current->bio_list` specially.

## Test/Build Signals

- Build coverage should catch includer API drift because this file depends on surrounding definitions from RAID1/RAID10.
- Resync tests should cover normal resync and user-requested check/repair, since their page-allocation models differ.
- Write tests should exercise bitmap-enabled and bitmap-disabled arrays, plug flushing, discard on devices without discard support, and faulty-device submission.
- Read-error tests should include read-ahead, nowait, invalid requests, bad-block overlap cases, and threshold-based device failure.
