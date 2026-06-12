# Research: sources/linux/fs/ext4/fsync.c

## Purpose
`fsync.c` implements ext4's `fsync`, `fdatasync`, and msync-backed file synchronization path. It coordinates data writeback, metadata persistence, journal or no-journal handling, fast commit integration, and cache flushes required for durability.

## Important APIs and Data Structures
The exported function is `ext4_sync_file(struct file *file, loff_t start, loff_t end, int datasync)`, installed as regular-file `.fsync` in `file.c`.

Internal helpers are `ext4_sync_parent()` for no-journal parent directory persistence, `ext4_fsync_nojournal()` for metadata buffer and inode table writeout without a journal, and `ext4_fsync_journal()` for journaled filesystems. The code uses `struct writeback_control`, `struct ext4_inode_info`, `journal_t`, transaction ids from `i_datasync_tid` and `i_sync_tid`, and a `needs_barrier` boolean to decide whether to issue `blkdev_issue_flush()`.

## Control Flow
`ext4_sync_file()` first rejects emergency filesystem states, asserts there is no current journal handle, traces entry, and returns early for read-only superblocks. Without a journal, it calls `ext4_fsync_nojournal()`, which syncs metadata buffer heads, writes the inode, recursively syncs newly created parent directories if needed, and requests a barrier when the mount has barriers enabled.

With a journal, `ext4_sync_file()` writes and waits for file data in the requested range, then calls `ext4_fsync_journal()`. Directory and special-file fsyncs force a full commit because fast commit does not support them. Regular files use `ext4_fc_commit()` for the relevant sync or datasync transaction id. If the journal will not send the required data barrier itself, the path issues a block-device flush.

Finally, writeback errors are checked and advanced with `file_check_and_advance_wb_err()`, and exit tracing records the result.

## Dependencies
The implementation depends on writeback helpers, buffer-head metadata tracking, block-device flushes, ext4 journal wrappers, JBD2 transaction state, and tracepoints. It also relies on inode state `EXT4_STATE_NEWENTRY` for parent directory sync in no-journal mode.

## Integration Points
`file.c` wires `ext4_sync_file()` into `ext4_file_operations`. `fast_commit.c` provides `ext4_fc_commit()`, which may perform a fast commit or fall back to full JBD2 commit. Directory creation paths set `EXT4_STATE_NEWENTRY`, which this file consumes in no-journal mode to close crash windows for newly created files and parent directories.

## Risks
Durability bugs here are high impact. The no-journal path must flush parent metadata for newly created files or crashes can lose directory entries. The journal path must select the correct transaction id for datasync versus full fsync. Barrier decisions must account for whether JBD2 will already send a data barrier, otherwise storage write caches can reorder durable metadata.

Fast commit is intentionally bypassed for directories and special files; changing that without replay support would risk incomplete recovery.

## Test and Build Signals
Build coverage follows from compiling ext4 regular file operations. Runtime signals include fsync tests on journaled and no-journal filesystems, datasync versus fsync metadata tests, directory fsync forcing full commits, barrier-enabled storage tests, and crash-recovery tests that create files then fsync them under both modes.
