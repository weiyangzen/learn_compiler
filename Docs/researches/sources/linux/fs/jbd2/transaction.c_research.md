# Research: sources/linux/fs/jbd2/transaction.c

## Purpose
This file implements JBD2 transaction and handle management. It starts and stops filesystem update handles, allocates and joins running transactions, enforces journal-space and reserved-credit limits, coordinates transaction barriers, grants metadata/create/undo access to buffer heads, tracks dirty metadata and forgotten buffers, handles folio invalidation/freeing, and files buffers and ordered-data inodes onto transaction lists.

## Important APIs and Data Structures
Key exported APIs include `jbd2__journal_start()`, `jbd2_journal_start()`, `jbd2_journal_start_reserved()`, `jbd2_journal_extend()`, `jbd2__journal_restart()`, `jbd2_journal_restart()`, `jbd2_journal_lock_updates()`, `jbd2_journal_unlock_updates()`, `jbd2_journal_get_write_access()`, `jbd2_journal_get_create_access()`, `jbd2_journal_get_undo_access()`, `jbd2_journal_dirty_metadata()`, `jbd2_journal_forget()`, `jbd2_journal_stop()`, `jbd2_journal_try_to_free_buffers()`, `jbd2_journal_invalidate_folio()`, buffer filing/refiling helpers, and ordered inode range helpers. Core structures are `transaction_t`, `handle_t`, `journal_t`, `journal_head`, `buffer_head`, `folio`, and `jbd2_inode`.

## Control Flow
Starting a handle allocates or reuses a `handle_t`, accounts revoke descriptor credits, optionally creates a reserved handle, then `start_this_handle()` waits for barriers, allocates a new transaction if needed, checks log space and transaction size, attaches the handle, increments update counts, and enters a NOFS allocation context. Write/create/undo access attaches a `journal_head`, performs copy-out when a buffer belongs to a committing transaction, cancels stale revoke records, and preserves committed data for undo operations. Dirty metadata consumes handle credits and moves buffers to `BJ_Metadata`; forget paths remove or refile buffers to `BJ_Forget`. Stopping a handle returns credits, may request and wait for a synchronous commit, drops transaction update counts, frees reserved handles, and exits NOFS context.

## Dependencies
The file depends on JBD2 log-space helpers, commit start/wait functions, revoke cancellation, checkpoint removal, buffer-head and folio APIs, VFS writeback helpers for ordered truncation, high-resolution timers for synchronous batching, slab allocation for `transaction_t`, tracepoints, and lockdep annotations for transaction commit ordering.

## Integration Points
Filesystem code uses this file for every journaled metadata update: start a handle, request buffer access, dirty or forget buffers, optionally file ordered-data inode ranges, and stop or restart the handle. Commit code consumes transaction buffer lists (`BJ_Metadata`, `BJ_Reserved`, `BJ_Shadow`, `BJ_Forget`) populated here. Revoke code is called when journaled buffers supersede pending revokes. VM and truncation paths call folio invalidation/freeing helpers to detach or pin buffers safely around committing transactions.

## Risks
Credit accounting and log-space checks protect commit from deadlocking on checkpointing, so off-by-one errors can corrupt logs or stall writers. Copy-out and `b_next_transaction` handling are race-sensitive when a running transaction modifies buffers still owned by a committing transaction. Dirty buffer state is split between VM dirty bits and JBD2 dirty bits; exposing the wrong bit at the wrong time risks write ordering bugs. Barriers must not block reserved handles needed by writeback. Folio invalidation can return `-EBUSY` when a partial page intersects a committing transaction and callers must retry after commit.

## Test and Build Signals
Build coverage requires JBD2 transaction cache setup, buffer-head/folio support, tracepoints, and writeback APIs. Runtime signals include successful nested handle reference handling, expected `-ENOSPC` for oversized credit requests, synchronous handles triggering commit wait, reserved handles starting without waiting for checkpoints, metadata buffers moving through reserved/metadata/shadow/forget lists, clean journal abort returns of `-EROFS` or `-EIO`, and truncate/free-buffer paths preserving data while older transactions commit.
