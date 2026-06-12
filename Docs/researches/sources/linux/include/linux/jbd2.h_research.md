# Research: sources/linux/include/linux/jbd2.h

## Purpose
`jbd2.h` is the central interface and structure definition header for the JBD2 journaling layer used by filesystems such as ext4. It describes on-disk journal formats, in-memory transaction and journal state, feature bits, buffer handling, revoke handling, recovery, checkpointing, fast commits, and the public journaling API.

## Important APIs and Data Structures
Major data structures include `journal_header_t`, `struct commit_header`, `journal_block_tag_t`, `journal_block_tag3_t`, `journal_superblock_t`, `struct jbd2_inode`, `struct jbd2_journal_handle`, `transaction_t`, and `journal_t`. Important APIs include `jbd2_journal_start()`, `jbd2__journal_start()`, `jbd2_journal_restart()`, access helpers for write/create/undo, `jbd2_journal_dirty_metadata()`, `jbd2_journal_forget()`, `jbd2_journal_stop()`, `jbd2_journal_flush()`, `jbd2_journal_load()`, `jbd2_journal_recover()`, `jbd2_journal_destroy()`, commit/checkpoint functions, revoke functions, and fast-commit helpers.

## Control Flow
Filesystem callers acquire a `handle_t`, reserve credits, attach modified buffers to the current transaction, and stop the handle to release credits. Transactions progress through running, locked, flush, commit, callback, and finished states. Commit logic writes metadata, data barriers, revoke records, commit blocks, then moves transactions to checkpoint lists. Recovery scans/revokes/replays log records using transaction IDs with wrap-safe `tid_gt()` and `tid_geq()`.

## Dependencies
The header depends on buffer heads, `journal-head.h`, block devices, timers, mutexes, bit spinlocks, crc32c, per-cpu counters, wait queues, and endian conversion helpers. It also has a non-kernel compatibility include path for e2fsprogs.

## Integration Points
Client filesystems plug in inode data submit/wait callbacks, commit callbacks, bmap functions, and fast-commit replay/cleanup callbacks. Buffer-head state bits connect JBD2 metadata ownership to the block layer. Superblock feature macros gate checksum, revoke, 64-bit, async commit, checksum v2/v3, and fast-commit formats.

## Risks
The locking hierarchy is strict: `j_list_lock`, buffer state locks, and journal state locks must not be inverted. Credit accounting mistakes can deadlock or corrupt the log. On-disk structure sizes and endian fields are ABI-sensitive. Feature-bit misuse can make journals unrecoverable by older kernels. Fast commits add callback ordering and replay risks.

## Test/Build Signals
Build signals come from ext4/JBD2 compilation, `CONFIG_JBD2_DEBUG`, and architecture endian builds. Runtime signals include xfstests/ext4 journal recovery, checksum, revoke, crash-replay, checkpoint pressure, fast-commit, and writeback-error tests.
