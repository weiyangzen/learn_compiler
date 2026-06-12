# Research: sources/linux/fs/jfs/jfs_logmgr.c

## Purpose

`jfs_logmgr.c` implements JFS journal lifecycle, log record packing, group commit, sync-point advancement, log buffer I/O, and log formatting. It is the runtime counterpart to the on-disk structures in `jfs_logmgr.h`: transactions call `lmLog()` to append after-image, map-update, mount, sync, and commit records; mount and unmount call `lmLogOpen()`, `lmLogClose()`, and `lmLogShutdown()` to activate or deactivate a journal.

## Important APIs/Data Structures

- Public entry points: `lmLog()`, `lmGroupCommit()`, `jfs_syncpt()`, `lmLogOpen()`, `lmLogInit()`, `lmLogClose()`, `jfs_flush_journal()`, `lmLogShutdown()`, `lmLogFormat()`, `jfsIOWait()`, and optional `jfs_lmstats_proc_show()`.
- Static write path helpers: `lmWriteRecord()` copies log data and record descriptors into the current `struct lbuf`; `lmNextPage()` finalizes full pages and allocates the next circular log page; `lmLogSync()` writes `LOG_SYNCPT` records and controls sync barriers.
- Static group commit helpers: `lmGCwrite()` builds a commit group from `log->cqueue`; `lmPostGC()` completes transaction state after log page I/O.
- Static log-open helpers: `open_inline_log()` uses the filesystem device and superblock log extent; `open_dummy_log()` supports `JFS_NOINTEGRITY`; `lmLogFileSystem()` edits the active filesystem UUID array in the log superblock.
- Buffer manager helpers: `lbmLogInit()`, `lbmAllocate()`, `lbmRead()`, `lbmWrite()`, `lbmDirectWrite()`, `lbmStartIO()`, `lbmIOWait()`, and `lbmIODone()` manage private journal pages outside the page cache.
- Global state includes `jfs_external_logs`, `dummy_log`, `jfs_log_mutex`, `jfsLCacheLock`, and the redrive list serviced by `jfsIOWait()`.

## Control Flow

Mounting calls `lmLogOpen()`. For normal external logs, it reuses an already-open `struct jfs_log` by device and UUID or allocates a new one, opens the block device, initializes the log with `lmLogInit()`, adds the filesystem to the active log-superblock list, then links `sbi->log_list` into `log->sb_list`. Inline logs skip the external-device list and derive `base` and `size` from `sbi->logpxd`. No-integrity mounts share a dummy in-memory log whose I/O completions are simulated.

`lmLogInit()` initializes locks, lists, the log buffer pool, and the current append cursor. For real logs it reads block 1, validates `LOGMAGIC`, `LOGREDONE`, UUID, and inline size, reads the end-of-log page, writes an initial `LOG_SYNCPT`, then marks the log superblock `LOGMOUNT` and increments the serial. It sets `logsize`, `lsn`, `syncpt`, `sync`, and `nextsync` for later wrap and sync-point decisions.

Transaction logging enters `lmLog()`, which serializes with `LOG_LOCK`. If a logged metadata page is present, it updates the metapage and transaction `lsn` placement on `log->synclist`, preserving the oldest dependent log sequence. `lmWriteRecord()` then appends modified line-vector data followed by `struct lrd`; a commit record queues the transaction on `log->cqueue` and records the page/eor where the commit landed. If enough bytes have been written since the last sync point, `lmLogSync()` flushes special inodes and writes a new sync-point record.

Group commit is initiated from `lmGroupCommit()`, `lmNextPage()`, or `jfs_flush_journal()`. `lmGCwrite()` groups all transactions whose commit records are on the same log page, marks the page committed up to the right eor, and submits the page. `lbmIODone()` invokes `lmPostGC()` for group-commit pages; `lmPostGC()` removes completed transactions from `cqueue`, wakes synchronous waiters, or hands non-`COMMIT_FORCE` work to `txLazyUnlock()`.

Unmount and final close call `jfs_flush_journal(log, 2)` and `lmLogShutdown()`. Shutdown writes a final sync point with replay target zero, writes the last page synchronously, updates the log superblock to `LOGREDONE` and stores the final end address, then releases private log buffers.

## Dependencies

This file depends on Linux block I/O (`bio_alloc`, `submit_bio`, block devices), kthreads/freezer support, wait queues, spinlocks, mutexes, and list primitives. Internal dependencies include `jfs_incore.h` for `JFS_SBI`, `jfs_metapage.h` for metapage logsync integration, `jfs_superblock.h` for mount state update callers, `jfs_txnmgr.h` for `struct tblock` and lazy unlock, `jfs_filsys.h` for mount/log flags, and `jfs_debug.h` assertions/statistics.

## Integration Points

- `jfs_mount_rw()` opens the log and writes a mount barrier record through `lmLog()`.
- `jfs_umount()` and `jfs_umount_rw()` flush the journal and close the log before clean superblock state is committed.
- `jfs_txnmgr.c` calls `lmLog()` for redo/map/commit records, `lmGroupCommit()` for commit durability, `jfs_flush_journal()` when locks are low or sync is needed, and `jfs_syncpt()` to release sync barriers.
- `jfs_metapage.c` removes metapages from `log->synclist` once home writeback completes; `lmLogSync()` uses that list to decide how far the sync point can advance.
- The I/O redrive thread `jfsIOWait()` is expected to be started by module-level JFS initialization outside this file.

## Risks

- Log page packing spans pages and mutates eor/header/trailer state; off-by-one errors around `LOGPTLRSIZE`, page wrap, or descriptor splits would corrupt replay.
- `lmLogSync()` can set `log_SYNCBARRIER`; failure to clear it through `txEnd()` and `jfs_syncpt()` can stall new transactions.
- `lmPostGC()` runs from I/O completion context and coordinates with lazy commit; transaction flags must remain valid until the user thread reaches `txEnd()`.
- The log buffer manager intentionally avoids the page cache to avoid allocation deadlocks; changes that reintroduce page-cache allocation in commit paths could deadlock under memory pressure.
- `LOG_LOCK`, `LOGGC_LOCK`, `LCACHE_LOCK`, and `LOGSYNC_LOCK` protect different state. Reordering these locks requires careful deadlock analysis.
- `open_dummy_log()` keeps dummy buffers allocated after close; no-integrity behavior relies on simulated completions and must not be treated as durable journaling.

## Test/Build Signals

- Build coverage requires `CONFIG_JFS_FS`; statistics code additionally requires `CONFIG_JFS_STATISTICS`.
- Runtime signals include successful mount/remount with inline, external, and no-integrity journal modes; journal UUID mismatch and dirty-log paths should fail with `-EINVAL`.
- Recovery-oriented tests should verify clean unmount writes `LOGREDONE`, crash after committed metadata replays correctly, and `LOG_MOUNT` barriers stop older records.
- Stress tests should exercise concurrent small commits, lazy commits, forced commits, log wrap pressure, low tlock pressure, and injected journal I/O errors.
