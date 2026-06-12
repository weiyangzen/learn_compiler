# Research: sources/linux/fs/gfs2/log.c

## Purpose
`log.c` implements GFS2 journal reservation, transaction commit, log flushing, Active Items List management, revoke accounting, ordered data flushing, journal header writes, and the `gfs2_logd` kernel thread. It is the central coordinator between in-core transactions, log operation callbacks, block writeback, and journal space accounting.

## Important APIs/Data Structures
- `gfs2_struct2blk`: computes descriptor block count for a number of log structures.
- `gfs2_log_try_reserve` and `gfs2_log_reserve`: reserve journal blocks and revoke capacity for transactions.
- `gfs2_log_release` and `gfs2_log_release_revokes`: return block and revoke reservations.
- `gfs2_log_commit`: merges/refunds a finished transaction into the in-core log and wakes `logd` when thresholds are crossed.
- `gfs2_log_flush`: serializes and runs `__gfs2_log_flush`.
- `gfs2_write_log_header`: writes a fully initialized on-disk log header, including sequence, tail, flags, statfs/quota inode addresses, local statfs deltas, hash, and crc.
- AIL state uses `sd_ail1_list`, `sd_ail2_list`, `tr_ail1_list`, `tr_ail2_list`, and `gfs2_bufdata::bd_tr`.
- Revoke state uses `sd_log_revokes`, `sd_log_num_revoke`, `sd_log_revokes_available`, and per-glock `gl_revokes`.

## Control Flow
Transactions reserve space with `gfs2_log_reserve`/`gfs2_log_try_reserve`, then commit through `gfs2_log_commit`. `log_refund` merges the transaction into `sd_log_tr`, recalculates the actual reserved space with `calc_reserved`, and releases unused blocks. If pinned/AIl pressure crosses thresholds, `gfs2_log_commit` wakes `gfs2_logd`.

Flushes run under `sd_log_flush_lock`. `__gfs2_log_flush` snapshots `sd_log_tr`, reserves minimum header/revoke space when there is no transaction, writes ordered data, invokes `lops_before_commit`, submits pending journal writes, writes log headers when the head/tail changed, invokes `lops_after_commit`, and queues buffers into AIL1. Synchronous, freeze, or shutdown flushes additionally empty AIL1 and may write shutdown headers.

AIL processing writes in-place buffers from AIL1, moves clean buffers to AIL2, and advances the log tail when journal entries are no longer needed. `gfs2_ail1_start_one` submits writeback per mapping/glock, `gfs2_ail1_empty_one` detects completed writes and optionally emits revokes, and `ail2_empty` frees old transactions as the tail advances.

`gfs2_logd` loops until stopped or withdrawn, periodically flushing journal data, starting AIL writeback, and honoring `SDF_FORCE_AIL_FLUSH`. It waits on `sd_logd_waitq` using configured `gt_logd_secs`.

## Dependencies
This file uses Linux writeback, buffer-head, bio, block-plug, kthread, freezer, and CRC APIs. It depends heavily on GFS2 transaction structures (`struct gfs2_trans`), log operation callbacks from `lops.h`, metadata I/O helpers, glock state, ordered/jdata helpers, inode mapping writeback, tracing, and on-disk GFS2 log header formats.

## Integration Points
- `lops.c` supplies `lops_before_commit`/`lops_after_commit` callbacks that serialize metadata, journaled data, and revokes.
- `ops_fstype.c` starts `gfs2_logd` and initializes log thresholds from the mounted journal descriptor.
- `recovery.c` consumes log headers written here and initializes log pointers from recovered heads.
- `meta_io.c` and filesystem write paths call `gfs2_remove_from_journal`/`gfs2_journal_wipe` to remove stale buffers from log tracking.
- Quota/statfs information is embedded into log headers so recovery can apply local deltas.

## Risks
- Journal space accounting must keep reserved and used block counts aligned; mismatches trigger withdraw assertions.
- AIL list manipulation requires correct locking order around `sd_log_lock` and `sd_ail_lock`; missed references can leak or prematurely free buffer heads.
- Error paths during withdraw must drain pinned buffers and pending transactions even if normal `after_commit` callbacks did not run.
- Barrier-disabled mode relies on ordered wait and explicit log I/O completion before header writes.
- Freeze/shutdown flush flags change journal liveness and require no pending revokes or mutable data in frozen mode.

## Test/Build Signals
- Build coverage should include `log.c`, `lops.c`, and recovery together because exported prototypes are cross-file.
- Runtime tracepoints include log block reservations, AIL flushes, and log flush start/end.
- Useful stress signals are mount/unmount, forced log flush, journal full conditions, ordered and journaled-data writes, withdraw-on-I/O-error, and freeze/shutdown paths.
- Long-running AIL flushes emit ten-minute diagnostics with detailed buffer state before possible withdraw.
