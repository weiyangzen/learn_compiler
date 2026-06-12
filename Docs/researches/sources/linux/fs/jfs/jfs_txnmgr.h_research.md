# Research: sources/linux/fs/jfs/jfs_txnmgr.h

## Purpose

`jfs_txnmgr.h` defines the transaction manager interface and the in-memory transaction/lock descriptors used to capture metadata changes before journal commit. It also defines commit flags, tlock flags, line/vector lock overlays, map-lock overlays, and the commit descriptor used internally by transaction logging.

## Important APIs/Data Structures

- Access macros: `tid_to_tblock()` maps transaction IDs to `TxBlock`; `lid_to_tlock()` maps lock IDs to `TxLock`.
- `struct tblock` tracks one active transaction: common logsync prefix, superblock, tlock list, wait queues, log transaction ID, group-commit state, commit record location, and create/delete payload.
- Commit flags include synchronous/forced/flush modes, map update modes (`COMMIT_PMAP`, `COMMIT_WMAP`, `COMMIT_PWMAP`), lifecycle operations (`COMMIT_DELETE`, `COMMIT_TRUNCATE`, `COMMIT_CREATE`, `COMMIT_LAZY`), and object identity (`COMMIT_PAGE`, `COMMIT_INODE`).
- `struct tlock` records a transaction's lock on a metapage or inode plus an overlay area used by `linelock`, `xtlock`, `maplock`, or `xdlistlock`.
- Tlock state/type bits identify page/inode/line locks, logged/map/free states, and metadata kinds such as inode, xtree, dtree, map, EA, ACL, data, and btroot.
- `struct linelock`, `struct xtlock`, `struct maplock`, and `struct xdlistlock` describe modified byte/slot ranges and extent updates.
- `struct commit` carries transaction ID, flags, log, superblock, inode list, and reusable `struct lrd` during commit.
- Exported APIs cover transaction begin/end/abort/commit, lock allocation, map and EA operations, quiesce/resume, lazy commit, and sync thread entry points.

## Control Flow

Callers start with `txBegin()` or anonymous transaction gating, then acquire tlocks with `txLock()` or `txMaplock()`. Modified ranges are recorded in the lock overlay with `txLinelock()` or specialized tree/map code. `txCommit()` walks the transaction's tlock list, translates overlays into log records via the log manager, writes a commit record, updates maps after the commit is durable, then releases tlocks and transaction state. `txEnd()` returns the `tblock` to the free list and may clear log sync barriers.

## Dependencies

The header includes `jfs_logmgr.h`, tying transaction state to journal record descriptors and logsync state. It also depends on JFS extent types (`pxd_t`, `dxd_t`, xad-like users), Linux inode and superblock declarations, metapage declarations, list and wait queue types, and JFS log record APIs.

## Integration Points

- `jfs_txnmgr.c` implements the declared transaction routines.
- Metadata subsystems use tlock type and operation bits to describe tree, map, inode, EA, ACL, and data changes.
- `jfs_logmgr.c` consumes `struct tblock` group-commit fields and calls `txLazyUnlock()`.
- `jfs_metapage.h` uses `COMMIT_PAGE` in the metapage logsync prefix and nohomeok logic.

## Risks

- `tid_t` and `lid_t` are 16-bit and affect overlay size/alignment; widening them changes tlock layout and memory use.
- The first fields of `struct tblock` must remain compatible with `struct logsyncblk`.
- Overlay structures share the fixed `tlock.lock[24]` area; adding fields or misaligning pointers can overwrite adjacent state.
- Maplock flag values mirror journal `LOG_*` update-map categories; mismatches can corrupt persistent/working allocation maps.

## Test/Build Signals

- Any header change should build all JFS metadata modules because transaction symbols are central.
- Tests should validate lock overlay capacity for line locks, xtree locks, and map-lock lists on 32-bit and 64-bit builds.
- Runtime transaction tests should cover all commit flag combinations that affect map update and lazy/forced commit paths.
