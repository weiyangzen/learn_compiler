# Research: sources/linux/fs/nilfs2/segment.c

## Purpose

`segment.c` implements the NILFS segment constructor and transaction machinery. It collects dirty file, metadata, DAT, sufile, checkpoint, and GC buffers; assigns log block numbers; writes segment buffers; updates sufile and checkpoint state; manages the background `segctord` thread; and provides explicit segment construction for sync and GC.

This is the central write path for the listed NILFS subset.

## Important APIs/Data Structures

- Construction modes: super-root logical segment, data-sync segment, file flush, and DAT flush.
- Collection stages: init, GC, file, ifile, cpfile, sufile, DAT, super root, dsync, and done.
- `struct nilfs_sc_operations` abstracts collection and binfo writing differences for normal files, DAT, and data-sync logs.
- Transaction APIs implemented here: `nilfs_transaction_begin()`, `nilfs_transaction_commit()`, and `nilfs_transaction_abort()`.
- Segment construction entry points:
  - `nilfs_construct_segment()`
  - `nilfs_construct_dsync_segment()`
  - `nilfs_clean_segments()`
  - `nilfs_attach_log_writer()`
  - `nilfs_detach_log_writer()`
- Key internal paths include dirty-buffer lookup, per-file scan, metadata collection, segment allocation/extension, block-number assignment, log preparation, write submission, write completion, abort cleanup, request notification, and log-writer thread loop.
- `struct nilfs_sc_info`, declared in `segment.h`, holds all segment-constructor state mutated here.

## Control Flow

Transactions begin by installing or nesting a `nilfs_transaction_info` in `current->journal_info`, taking a read lock on `ns_segctor_sem`, and optionally checking free-space pressure. Commit marks the transaction as having changes, starts the constructor timer or flushes if dirty blocks exceed the watermark, releases the segment semaphore, and optionally performs synchronous construction.

The main constructor starts by moving dirty inodes from `nilfs->ns_dirty_files` into `sci->sc_dirty_files`, ensuring inode blocks are present in the ifile. It then creates segment buffers, collects dirty buffers in stage order, grows segment buffers if metadata/checkpoint stages overflow, assigns physical block numbers through bmap assignment, fills finfo/binfo entries, finalizes checkpoints, fills the super root, updates sufile usage, prepares folios/checksums, submits BIOs through `segbuf.c`, waits when needed, and completes folio/buffer state.

Failure paths redirty collected inodes, cancel pending sufile frees, cancel segment usage updates, free incomplete logs, mark failed segments erroneous when needed, and end folio writeback appropriately.

The `segctord` thread waits for timer expiry, explicit sync requests, or flush requests. It chooses a mode, enters writer transaction context, constructs logs, notifies synchronous waiters, and retries unclosed logical segments through the timer.

GC cleaning saves DAT metadata to a shadow map, prepares clean-segment arguments, moves GC inodes into constructor state, writes a checkpointing segment, optionally discards freed segments, then clears the shadow map.

## Dependencies

This file includes the listed `nilfs.h`, `page.h`, `segment.h`, `sufile.h`, and `segbuf.h`, plus several local headers not in this work item and Linux page-cache, buffer, writeback, BIO, kthread, freezer, CRC, folio-batch, and scheduler APIs. Within the listed set, it relies heavily on:

- `nilfs.h` for inode state, transaction flags, logging, operation declarations, and root metadata.
- `segment.h` for constructor state structures and public prototypes.
- `segbuf.h` for log staging and write submission.
- `sufile.h` for segment allocation, free, scrap, mark-dirty, and live-block updates.
- `page.h` for folio/buffer dirty-state handling.

## Integration Points

- `namei.c` wraps namespace changes in transactions implemented here.
- `super.c` calls construction during sync, resize, recovery, remount, unmount, and log-writer attachment/detachment.
- `recovery.c` attaches the log writer and calls `nilfs_construct_segment()` after roll-forward salvage.
- `sufile.c` is the persistent allocator that this file updates before and after log writes.
- `segbuf.c` performs the actual BIO submission for logs assembled here.
- `page.c` helpers are used to prepare and complete folio writeback state.

## Risks

- The constructor has many interdependent state machines: transaction nesting, collection stage, segment-buffer position, sufile allocation, checkpoint finalization, and background request sequencing.
- `current->journal_info` misuse can deadlock or corrupt another filesystem's state; this file explicitly saves foreign values but all paths must restore them.
- Segment overflow handling retries collection with more segment buffers only after certain stages. Mistakes can produce partial metadata updates or excessive allocation.
- Sufile freeing is provisional until a super-root log is written. Abort paths must cancel all completed frees and cleanly release newly allocated next segments.
- Folio writeback completion handles normal data, btree node buffers, segment summaries, and super roots differently. Missing a dirty or writeback transition can lose data or hang writeback.
- Background waiter sequencing uses 32-bit counters and wait queues. Missed notifications would block `nilfs_construct_segment()` callers.
- Dsync construction deliberately avoids full checkpoints in common cases; strict order, unclosed logs, or discontinued state force full sync to maintain consistency.

## Test/Build Signals

- Build coverage validates many cross-file contracts: transaction prototypes, `struct nilfs_sc_info`, segbuf APIs, sufile APIs, and folio helpers.
- Runtime signals include clean create/write/fsync/unlink/checkpoint cycles, no dirty inode leaks after segment writes, and correct super-root creation frequency.
- Sync tests should verify `nilfs_construct_segment()` waiters are notified and `nilfs_construct_dsync_segment()` writes only eligible data-sync logs.
- GC tests should verify `nilfs_clean_segments()` preserves DAT shadow state on error, frees target segments only after checkpointing, and removes written GC inodes.
- Fault-injection tests should cover BIO errors, ENOSPC during segment allocation, bmap assignment failures, and shutdown while dirty files or iput work remain.
