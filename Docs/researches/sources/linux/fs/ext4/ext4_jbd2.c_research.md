# Research: sources/linux/fs/ext4/ext4_jbd2.c

## Purpose
`ext4_jbd2.c` implements ext4's runtime wrappers around the JBD2 journal API. It selects inode data journaling mode, starts and stops transactions, handles the no-journal pseudo-handle path, ensures transaction credits, checks journal/device error state, obtains journal access to buffers, forgets or revokes freed blocks, and marks metadata dirty.

## Important APIs and Data Structures
The exported functions are `ext4_inode_journal_mode()`, `__ext4_journal_start_sb()`, `__ext4_journal_stop()`, `__ext4_journal_start_reserved()`, `__ext4_journal_ensure_credits()`, `__ext4_journal_get_write_access()`, `__ext4_forget()`, `__ext4_journal_get_create_access()`, and `__ext4_handle_dirty_metadata()`. Internal helpers include `ext4_get_nojournal()`, `ext4_put_nojournal()`, `ext4_journal_check_start()`, `ext4_journal_abort_handle()`, and `ext4_check_bdev_write_error()`.

The main data structures are JBD2 `handle_t`, `journal_t`, `struct buffer_head`, `struct super_block`, `struct inode`, and ext4's `struct ext4_sb_info`. No-journal mode encodes a small reference count directly in `current->journal_info` as a non-pointer `handle_t *`, bounded by `EXT4_NOJOURNAL_MAX_REF_COUNT`.

## Control Flow
`ext4_inode_journal_mode()` first returns writeback mode when no journal exists. With a journal, it chooses journal-data mode for non-regular files, EA inodes, global journal-data mode, or per-inode journal-data mode without delayed allocation, except encrypted regular files fall back to ordered mode. Otherwise it follows the mounted data mode, ordered or writeback.

Transaction start runs tracing, calls `ext4_journal_check_start()` to reject forced shutdown, emergency read-only, read-only superblocks, frozen superblocks, and aborted journals, then either returns a no-journal pseudo-handle or calls `jbd2__journal_start()`. Stop distinguishes no-journal handles, handles without a transaction, and normal transaction handles, then reports errors via `__ext4_std_error()`.

Credit management returns success for no-journal handles, rejects aborted handles, compares current buffer and revoke credits, and extends the journal handle when needed. Buffer access wrappers call JBD2 get-write or get-create access for valid journal handles; without a valid handle, write access checks the backing block device errseq to detect async metadata writeback errors. Metadata checksum triggers are installed when a non-`EXT4_JTR_NONE` trigger is requested and metadata checksums are enabled.

`__ext4_forget()` chooses between no-journal buffer forgetting, `jbd2_journal_forget()`, and `jbd2_journal_revoke()` based on whether the freed block is metadata, whether data journaling is active, and whether the inode journals data. `__ext4_handle_dirty_metadata()` marks buffers metadata/priority/uptodate, then either calls `jbd2_journal_dirty_metadata()` or marks/synchronously writes the buffer in no-journal mode.

## Dependencies
The file includes `ext4_jbd2.h`, `ext4.h`, JBD2, buffer-head behavior, VFS inode/superblock state, errseq writeback tracking, ext4 tracing, metadata checksum triggers, ext4 error reporting, and mount-option helpers such as `test_opt()`.

## Integration Points
Most ext4 mutating code reaches this file through macros in `ext4_jbd2.h`, which inject caller function and line information. Inode, directory, allocation, extent, orphan, xattr, quota, resize, and superblock update paths use these wrappers to bracket metadata changes. The file integrates with JBD2 transaction handles and commit logic, ext4 tracepoints, block-device writeback error tracking, metadata checksum triggers stored in `s_journal_triggers`, and ext4's error/remount-readonly handling.

## Risks
The no-journal path depends on small integer pseudo-handles not being mistaken for real pointers. Transaction start must consistently reject aborted or read-only states or metadata updates can proceed after a journal failure. Credit accounting errors can cause JBD2 failures in the middle of metadata updates. Forget versus revoke decisions are data-mode-sensitive; wrong choices can resurrect freed metadata or leak stale journaled data. Dirty metadata error handling usually indicates an aborted journal or severe bug, so callers must propagate errors and avoid continuing with inconsistent metadata.

## Test and Build Signals
Build signals include successful ext4 builds with JBD2 and tracepoint support. Runtime signals include clean operation in journaled, ordered, writeback, and no-journal configurations; correct remount/error behavior after journal abort or block-device writeback errors; and xfstests covering metadata update failure, data journaling, truncate/free/revoke behavior, fsync, orphan recovery, and metadata checksum paths.
