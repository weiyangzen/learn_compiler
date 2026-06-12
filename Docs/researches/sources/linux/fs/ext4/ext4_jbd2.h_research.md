# Research: sources/linux/fs/ext4/ext4_jbd2.h

## Purpose
`ext4_jbd2.h` is the private ext4-to-JBD2 interface. It defines transaction credit formulas, handle operation types, journaling wrapper macros, no-journal handle validation, inline helpers for extending/restarting transactions, inode writeback ordering hooks, data-mode predicates, direct-I/O journaling constraints, and journal destruction sequencing.

## Important APIs and Data Structures
Transaction credit macros include `EXT4_SINGLEDATA_TRANS_BLOCKS()`, `EXT4_XATTR_TRANS_BLOCKS`, `EXT4_DATA_TRANS_BLOCKS()`, `EXT4_META_TRANS_BLOCKS()`, `EXT4_MAX_TRANS_DATA`, `EXT4_RESERVE_TRANS_BLOCKS`, `EXT4_INDEX_EXTRA_TRANS_BLOCKS`, and quota-related credit macros. Operation type constants `EXT4_HT_*` tag journal handles for tracing and diagnostics.

The primary wrapper APIs are `ext4_journal_start_sb()`, `ext4_journal_start()`, `ext4_journal_start_with_reserve()`, `ext4_journal_start_with_revoke()`, `ext4_journal_stop()`, `ext4_journal_start_reserved()`, `ext4_journal_get_write_access()`, `ext4_journal_get_create_access()`, `ext4_handle_dirty_metadata()`, and `ext4_forget()`. Inline helpers include `ext4_handle_valid()`, `ext4_handle_sync()`, `ext4_handle_is_aborted()`, `ext4_journal_extend()`, `ext4_journal_restart()`, `ext4_journal_ensure_credits()`, `ext4_journal_blocks_per_folio()`, `ext4_journal_force_commit()`, `ext4_jbd2_inode_add_write()`, `ext4_jbd2_inode_add_wait()`, `ext4_update_inode_fsync_trans()`, `ext4_should_journal_data()`, `ext4_should_order_data()`, `ext4_should_writeback_data()`, `ext4_free_data_revoke_credits()`, `ext4_should_dioread_nolock()`, and `ext4_journal_destroy()`.

## Control Flow
Callers start transactions through macros that forward to `__ext4_journal_start_sb()` or `__ext4_journal_start()` with the current source line, requested handle type, buffer credits, optional reserved credits, and revoke credits. Metadata mutation then obtains write/create access, dirties metadata buffers, and eventually stops the handle. The wrapper macros add `__func__` and `__LINE__` to error paths so failures can be reported with precise origin.

Credit control flows use `__ext4_journal_ensure_credits()` and the `ext4_journal_ensure_credits_fn()` macro. If extension fails but restart is possible, the caller-supplied cleanup expression runs before `ext4_journal_restart()` starts a fresh transaction with the requested credits. Fsync tracking updates `i_sync_tid` and `i_datasync_tid` from the handle's transaction ID when the handle is valid and not aborted.

Data-mode predicates call `ext4_inode_journal_mode()` from the C file and mask the returned journal/ordered/writeback bits. `ext4_should_dioread_nolock()` allows the direct-I/O read no-lock path only for regular extent files with no data journaling, with the mount option enabled and delayed allocation active. Journal destruction sets an ext4 mount flag, forces a commit, flushes superblock update work, destroys JBD2 state, and clears `s_journal`.

## Dependencies
The header depends on `linux/fs.h`, `linux/jbd2.h`, and `ext4.h`. It uses ext4 mount options, quota capability helpers, inode-private state, JBD2 handle and inode APIs, workqueue flushing, and superblock error/commit support implemented elsewhere.

## Integration Points
This header is included by `ext4_jbd2.c` and by ext4 files that modify metadata. It is the standard boundary between ext4 allocation, inode, directory, extent, orphan, xattr, resize, and quota code and the underlying JBD2 journal. It also integrates data writeback ordering with JBD2's ranged inode write/wait APIs and with ext4 fsync transaction tracking.

## Risks
Transaction credit formulas are conservative assumptions baked into many callers; undercounting can cause transaction extension/restart failures during metadata mutation. `ext4_handle_valid()` treats small integer pseudo-handles as no-journal handles, so callers must not pass NULL as though it were a valid handle. The `ext4_journal_ensure_credits_fn()` macro evaluates a cleanup expression during restart handling and requires callers to understand its nonzero return convention. `ext4_should_dioread_nolock()` has correctness constraints around `b_private`, extents, delayed allocation, and data journaling. `ext4_journal_destroy()` must remain synchronized with commit-thread and superblock-update work to avoid use-after-destroy behavior.

## Test and Build Signals
Build signals include successful compilation for quota and non-quota configurations, journal and no-journal ext4 configurations, and Kconfig combinations involving DIO read no-lock and data journaling. Runtime signals include xfstests for fsync persistence, data=journal/order/writeback modes, quota updates, metadata credit exhaustion, truncate and block revoke paths, direct I/O, and clean unmount or journal destroy with no pending superblock update work.
