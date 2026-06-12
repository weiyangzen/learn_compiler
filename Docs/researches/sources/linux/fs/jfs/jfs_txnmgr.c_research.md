# Research: sources/linux/fs/jfs/jfs_txnmgr.c

## Purpose

`jfs_txnmgr.c` implements JFS transaction management. It allocates transaction blocks and transaction locks, records metadata modifications, converts tlocks into journal records, performs group/lazy commit coordination with the log manager, updates persistent and working allocation maps after commit, releases metapages/inodes, and runs background sync/lazy-commit threads.

## Important APIs/Data Structures

- Public APIs include `txInit()`, `txExit()`, `txBegin()`, `txBeginAnon()`, `txEnd()`, `txLock()`, `txMaplock()`, `txLinelock()`, `txCommit()`, `txFreeMap()`, `txEA()`, `txFreelock()`, `txAbort()`, `txLazyUnlock()`, `txQuiesce()`, `txResume()`, `jfs_lazycommit()`, `jfs_sync()`, and statistics proc show functions.
- Global tables: `TxBlock` stores `struct tblock` transaction state; `TxLock` stores `struct tlock` lock/log descriptors.
- `TxAnchor` tracks free transaction IDs, free tlocks, lock pressure, anonymous transaction inode lists, lazy unlock queue, and wait queues.
- Tunables: `nTxBlock` and `nTxLock` module parameters bound table sizes; `TxLockLWM/HWM/VHWM` control low-lock behavior; `jfs_tlocks_low` wakes the sync thread.
- Static log-format helpers: `diLog()`, `dataLog()`, `dtLog()`, `xtLog()`, and `mapLog()` translate tlock types to `struct lrd` records and maplocks.
- Static post-commit helpers: `txForce()`, `txUpdateMap()`, `txAllocPMap()`, `txRelease()`, `txUnlock()`, `txLazyCommit()`, and `LogSyncRelease()`.

## Control Flow

`txInit()` sizes and allocates transaction and lock tables, initializes free lists and wait queues, and prepares anonymous/lazy lists. `txBegin()` blocks on log sync barriers, quiesce state, high tlock pressure, or no free transaction IDs, then allocates a `tblock`, assigns a log transaction ID, and increments `log->active`. `txBeginAnon()` applies the same barrier/pressure gating for anonymous file write locks without allocating a transaction ID.

`txLock()` binds a tlock to a metapage or inode. Existing locks owned by the same tid are reused. Anonymous locks (`tid == 0`) can be inherited by a real transaction during commit. New metapage locks call `metapage_nohomeok()` so home writeback waits for journaling. The tlock is linked either to the transaction list or the inode's anonymous lock list.

`txCommit()` validates read-write state, starts a real transaction for anonymous commits, sorts inodes by descending inode number to reduce deadlock risk, inherits anonymous tlocks, writes dirty on-disk inodes via `diWrite()`, calls `txLog()` to emit after-image and map-update records, writes a `LOG_COMMIT`, and waits or queues through `lmGroupCommit()`. Forced commits synchronously force pages and update allocation maps in the caller; lazy commits defer map update and unlock to `jfs_lazycommit()`.

`txLog()` walks all tlocks and dispatches based on `tlckTYPE`. `diLog()` logs inode pages or no-redo inode extents. `dataLog()` logs directory table data pages. `dtLog()` handles dtree new/extend/entry/free/relocate cases. `xtLog()` handles xtree growth, truncation, delete/free, relocation, and maplock construction. `mapLog()` emits allocation-map-only records, including EA/ACL and relocate/truncate extents.

After the commit record is durable, `txUpdateMap()` applies allocation/free maplocks to persistent and/or working maps using `dbUpdatePMap()`, `dbFree()`, and inode-map updates. `txRelease()` and `txUnlock()` free tlocks, release metapages, and clear inode page-lock state. Lazy commit serializes per superblock through `IN_LAZYCOMMIT`, updates maps, marks the tblock committed, wakes waiters, unlocks, and ends the transaction.

`txQuiesce()` sets `log_QUIESCE`, drains anonymous transactions by committing affected inodes, and flushes the journal. `txResume()` clears the quiesce bit. `jfs_sync()` wakes when tlocks are low and commits anonymous locks to free them.

## Dependencies

The file depends on Linux vmalloc, kthreads, freezer, completion/wait queues, module parameters, seq files, and inode state helpers. JFS dependencies include incore inode/superblock state, metapages, on-disk dinodes, inode/block maps, extent/tree descriptor helpers, log manager APIs, and debug/statistics macros.

## Integration Points

- Filesystem modification paths call `txBegin()`, `txLock()`, `txMaplock()`, `txLinelock()`, `txCommit()`, and `txEnd()`.
- The log manager calls `txLazyUnlock()` after non-forced commit records reach disk.
- The metapage layer relies on transaction nohomeok/homeok discipline to protect journal ordering.
- Block and inode map code receive persistent/working map updates through `txAllocPMap()`, `txFreeMap()`, `diUpdatePMap()`, and map-lock records.
- Mount/remount/sync paths use `txQuiesce()`, `txResume()`, `jfs_sync()`, and journal flush interactions.

## Risks

- Tlock list ordering matters for truncate and tree updates; reordering can free child/parent pages incorrectly.
- Lazy commit can allow metadata pages to be modified before map update; the code copies small extent lists into tlocks or disables lazy commit when pointers into mutable pages would be unsafe.
- Lock pressure handling (`jfs_tlocks_low`) is essential to avoid tlock exhaustion; background sync must make progress without deadlocking on the same locks.
- `COMMIT_FORCE`, `COMMIT_LAZY`, `COMMIT_DELETE`, `COMMIT_TRUNCATE`, and map flags interact across log, map, and inode release paths; missing a flag can leak blocks or replay stale metadata.
- Anonymous transaction inheritance manipulates linked lists by lock IDs; list corruption can strand locks or double-free tlocks.

## Test/Build Signals

- Build coverage requires JFS plus optional statistics proc code under `CONFIG_JFS_STATISTICS`.
- Transaction tests should exercise create, delete, truncate, directory split/extend, xtree growth, EA extent changes, and forced inode-map updates.
- Stress tests should include concurrent commits, lazy commit ordering per superblock, low tlock pressure, sync barriers, quiesce/resume, and abort/error paths.
- Crash-recovery tests should verify emitted redo/no-redo/update-map records reconstruct metadata and maps correctly.
