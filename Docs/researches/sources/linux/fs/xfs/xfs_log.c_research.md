# Research: sources/linux/fs/xfs/xfs_log.c

## Purpose
`xfs_log.c` implements the core XFS log manager: log mount/recovery setup, log space reservation tickets, in-core log buffer state transitions, physical log writes, log forcing, idle-log covering, unmount records, and forced shutdown propagation. It is the bridge between transaction/CIL code and the block layer writes that make journal records durable.

## Important APIs/data structures
- `struct xlog_write_data` tracks a single `xlog_write` operation: ticket, current iclog, bytes left, record count, copied data count, and current log offset.
- `xfs_log_mount`, `xfs_log_mount_finish`, `xfs_log_mount_cancel`, `xfs_log_unmount`, `xfs_log_quiesce`, and `xfs_log_clean` manage log lifecycle around mount, recovery, freeze/quiesce, and unmount.
- `xfs_log_reserve`, `xfs_log_regrant`, `xfs_log_ticket_regrant`, `xfs_log_ticket_ungrant`, `xlog_ticket_alloc`, `xfs_log_ticket_get`, and `xfs_log_ticket_put` manage reservation tickets and log grant accounting.
- `xlog_write`, `xlog_write_one_vec`, `xlog_state_get_iclog_space`, `xlog_state_release_iclog`, `xlog_state_switch_iclogs`, and `xlog_sync` copy formatted regions into in-core log buffers and submit them to disk.
- `xfs_log_force` and `xfs_log_force_seq` force all current log state or a CIL checkpoint sequence to stable storage.
- `xlog_force_shutdown` atomically transitions the log to shutdown, wakes grant/force/CIL waiters, and drains pending callbacks.
- `xlog_cksum`, `xlog_pack_data`, `xlog_split_iclog`, and `xlog_write_iclog` encode log record headers, cycle data, CRCs, split-wrap writes, flush/FUA flags, and block-device BIO submission.
- `xfs_log_check_lsn` validates metadata LSNs against the current in-core log head.

## Control flow
Mounting calls `xlog_alloc_log` to allocate `struct xlog`, build the circular iclog ring, initialize grant heads, choose iclog geometry, create the log I/O workqueue, and initialize the CIL. `xfs_log_mount` then initializes the AIL, optionally runs recovery with `xlog_recover`, creates the log sysfs node, clears active recovery state, and calls `xlog_cil_init_post_recovery`. `xfs_log_mount_finish` completes phase-two recovery, starts periodic log work, forces recovered state stable, pushes the AIL, drains buffers, and clears the recovery-needed bit.

Transaction reservation enters through `xfs_log_reserve` or rolling-transaction `xfs_log_regrant`. Both compute ticket needs and pass through `xlog_grant_head_check`, which has a lockless fast path and a locked wait path that wakes older waiters fairly, pushes the AIL when log space is exhausted, and returns `-EIO` on shutdown. Space is returned by ticket ungrant/regrant and by `xlog_grant_return_space` when the AIL head advances after checkpoint completion.

Formatted log vectors reach `xlog_write`. The function obtains iclog space, lets the CIL record start/commit write state when a CIL context is present, copies each `xfs_log_vec` fully or through continuation records if it spans iclogs, updates operation counts, and releases the iclog. `xlog_state_get_iclog_space` serializes access to the head iclog, assigns LSNs on the first write to an iclog, switches full buffers to `WANT_SYNC`, and waits when the ring has no active buffer. `xlog_state_release_iclog` records the tail LSN when stability is required, decrements the reference count, and submits a `WANT_SYNC` buffer with `xlog_sync` when the last writer leaves.

`xlog_sync` calculates roundoff, accounts padding against the ticket or grant heads, stamps cycle data, sets header length and CRC, handles wrap-around cycle adjustments, verifies debug invariants, and calls `xlog_write_iclog`. The BIO completion path queues `xlog_ioend_work`, which converts block status to errors, forces shutdown on failures, marks the iclog done syncing, and releases the iclog semaphore. Completion then runs `xlog_state_do_callback`, which processes iclogs in LSN order, runs CIL committed callbacks outside `l_icloglock`, marks iclogs dirty/active, updates cover state, and wakes force/flush waiters.

Forcing first flushes the CIL. `xfs_log_force` scans the current/previous iclog state, switches or flushes active buffers as needed, adds flush/FUA requirements, and optionally waits on `ic_force_wait`. `xfs_log_force_seq` asks `xlog_cil_force_seq` for the checkpoint commit LSN, then forces the matching iclog with `xlog_force_lsn`, retrying once when it deliberately slept behind an older syncing iclog.

Quiesce/unmount flow cancels periodic log work, forces the log, pushes and waits for the AIL and data device buffers, covers the log with dummy superblock transactions when needed, and writes an unmount record if the filesystem is writable and summary counters are trusted. Final unmount waits for in-flight iclog completions, destroys the AIL/sysfs state, and deallocates CIL, iclogs, workqueue, and `struct xlog`.

Forced shutdown serializes through `XLOG_SHUTDOWN_STARTED`, optionally forces outstanding log state before setting `XLOG_IO_ERROR`, marks the mount shutdown, wakes grant waiters, CIL start/commit waiters, force waiters, and shutdown callbacks, and wakes zoned RT waiters when applicable.

## Dependencies
This file depends on XFS mount, superblock, transaction, CIL, AIL, recovery, sysfs, trace, health, errortag, quota/log-format, and zone-allocation definitions. It uses Linux kernel workqueues, delayed work, wait queues, spinlocks, semaphores, atomics, BIO submission helpers, CRC helpers, memory allocation, cache flush/FUA block flags, list APIs, and scheduler primitives.

## Integration points
`xfs_log.c` is called by transaction code for reservation and ticket lifecycle, by CIL code for `xlog_write`, `xlog_write_one_vec`, `xlog_state_release_iclog`, and grant-space return, by recovery code through mount setup and finish/cancel paths, by AIL code through tail-space updates and wakeups, and by metadata verifiers through `xfs_log_check_lsn`. The block layer integration is isolated in `xlog_write_iclog`, while CIL checkpoint completion is integrated through iclog callback lists processed by `xlog_cil_process_committed`.

## Risks
Grant accounting is performance-sensitive and correctness-critical; stale tail-space ordering, missing wakeups, or incorrect ticket reservation math can deadlock transaction commits or overrun the log. Iclog state transitions rely on strict locking and reference-count rules; releasing callbacks too early, reusing iclogs out of order, or failing to set flush/FUA flags can break recovery ordering. Wrap-around logic touches cycle numbers, CRCs, and split BIOs, so off-by-one errors can make recovery reject valid records or accept torn ones. Shutdown handling must avoid recursive log forcing after I/O errors and must wake all waiters without freeing iclogs or CIL contexts prematurely.

## Test/build signals
Useful build signals are `CONFIG_XFS_FS` builds with CRC-enabled filesystems, external logs, debug/error injection, realtime/zoned options, and varying log buffer sizes. Runtime signals include xfstests log recovery, forced shutdown, log wrap, external-log cache-flush, freeze/thaw, unmount-record, CIL force, and metadata verifier tests. Debug builds exercise `xlog_verify_iclog`, `xlog_verify_tail_lsn`, log bad-CRC injection, reservation-overrun warnings, and lockdep annotations around iclog and grant wait paths.
