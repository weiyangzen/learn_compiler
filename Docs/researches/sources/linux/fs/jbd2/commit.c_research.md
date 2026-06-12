# Research: sources/linux/fs/jbd2/commit.c

## Purpose
This file implements the JBD2 transaction commit pipeline. It moves a running transaction through locked, flush, log, commit-record, checkpoint, callback, and finished states while preserving filesystem metadata ordering and journal recoverability.

## Important APIs and Data Structures
The central public function is `jbd2_journal_commit_transaction`. Exported helpers are `jbd2_submit_inode_data`, `jbd2_wait_inode_data`, and `jbd2_journal_finish_inode_data_buffers`. Important helpers include `journal_submit_commit_record`, `journal_wait_on_commit_record`, `journal_submit_data_buffers`, `journal_finish_inode_data_buffers`, `jbd2_checksum_data`, `write_tag_block`, and `jbd2_block_tag_csum_set`. Core data structures include `journal_t`, `transaction_t`, `struct journal_head`, descriptor and commit buffer_heads, inode dirty lists, revoke/log buffer lists, and transaction statistics.

## Control Flow
Commit starts by handling a previously flushed journal superblock, blocking fast commits, locking the running transaction, waiting for updates, and releasing unused reserved buffers. It cleans old checkpoint lists, switches revoke tables, changes the transaction to flushing state, and submits ordered inode data. It then writes revoke records and iterates metadata buffers, allocating descriptor blocks, assigning journal log blocks, creating temporary shadow buffers, writing tags and checksums, and submitting batched journal I/O. After data and metadata I/O, it optionally flushes the filesystem device, writes the commit record, waits for journal I/O completion, handles async-commit barriers, updates the journal tail, processes the forget list into checkpoints or frees buffers, links the transaction to checkpoint tracking, invokes commit callbacks, marks the transaction finished, and wakes waiters.

## Dependencies
The file depends on `linux/jbd2.h`, buffer-head and bio I/O, CRC32 and JBD2 checksum helpers, page-cache writeback wait APIs, block-device flushes, revoke handling, checkpoint helpers, journal locks, and JBD2 tracepoints.

## Integration Points
Filesystem transaction code supplies dirty metadata buffers and `jbd2_inode` data ranges. Checkpoint code consumes checkpoint lists created at the end of commit. Revoke, recovery, and journal management objects in the same module provide descriptor allocation, log block allocation, revoke record writing, transaction waiting, callbacks, and abort handling.

## Risks
The commit path enforces journaling ordering, so barrier/FUA decisions, checksum generation, descriptor tags, revoke records, and commit-record timing are critical. It intentionally drops locks around I/O and callbacks, creating race-sensitive rechecks. Abort paths must still clean up descriptor, shadow, forget, and checkpoint state without losing references.

## Test and Build Signals
Tracepoints for start/end commit, commit locking/flushing/logging, run stats, inode data submission, and checkpoint stats are useful signals. Tests should cover ordered data mode, metadata-heavy transactions, revokes, checksummed and async commits, external journals, barrier on/off behavior, journal aborts, crash recovery, fast-commit interaction, and small-journal pressure.
