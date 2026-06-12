# Research: sources/linux/fs/gfs2/recovery.c

## Purpose
`recovery.c` implements GFS2 journal replay and recovery orchestration for dirty journals. It reads journal blocks, tracks revoke records, validates log headers, scans active log descriptors in recovery passes, replays metadata and journaled data through log operations, applies local statfs deltas, writes a clean journal header, and reports recovery results to the lock manager.

## Important APIs/Data Structures
- `gfs2_recovery_wq`: global workqueue for journal recovery jobs.
- `gfs2_replay_read_block`: maps a journal logical block to disk and reads it with metadata readahead.
- `gfs2_revoke_add`, `gfs2_revoke_check`, `gfs2_revoke_clean`: replay-time revoke tracking.
- `__get_log_header`: validates on-disk log headers using magic/type/block number, v1 hash, crc32c, and extracts host-order fields.
- `gfs2_recover_func`: workqueue body that locks, scans, replays, cleans, and reports one journal.
- `gfs2_recover_journal`: schedules recovery and optionally waits.
- `gfs2_log_pointers_init`: initializes local in-memory log pointers from a recovered journal head.
- `foreach_descriptor`: scans active journal region and dispatches descriptor contents to `lops_scan_elements`.

## Control Flow
Recovery is scheduled by `gfs2_recover_journal`, which sets `JDF_RECOVERY`, queues `jd_work`, and optionally waits. `gfs2_recover_func` refuses recovery on withdrawn filesystems or spectator mounts, takes the target journal glock when recovering another node, validates the journal descriptor, finds the journal head via `gfs2_find_jhead`, and checks whether the journal was cleanly unmounted.

Dirty journals are replayed under `sd_freeze_mutex` and `sd_log_flush_lock`. The code rejects replay when frozen or when recovery would require writes to a read-only block device. It then runs two descriptor passes from `head.lh_tail` to `head.lh_blkno`: pass 0 collects revokes, pass 1 replays non-revoked log elements through `lops.c` callbacks. After replay it applies local statfs changes to the master statfs inode, zeros the local statfs inode, writes a recovery clean header, unlocks, and reports `LM_RD_SUCCESS`.

On errors or busy journal glocks, recovery reports `LM_RD_GAVEUP`, stores `jd_recover_error`, clears `JDF_RECOVERY`, and wakes waiters. Successful recovery of this node's own journal also calls `gfs2_log_pointers_init`.

## Dependencies
This file uses Linux workqueue, buffer-head, CRC, ktime, and module infrastructure. It depends on GFS2 bmap, glock/glops, log, log operations, metadata I/O, super/statfs, utility checks, and directory helpers.

## Integration Points
- `ops_fstype.c` calls `gfs2_recover_journal` during mount and first-mounter recovery.
- `lock_dlm.c` schedules failed journal recovery through `gfs2_recover_set` elsewhere and receives results through the lock-manager `lm_recovery_result` hook.
- `lops.c` provides journal head discovery and descriptor replay callbacks.
- `log.c` provides `gfs2_write_log_header`; recovery uses it to mark journals clean and to initialize local log pointers.
- Statfs inodes initialized during mount are updated here during replay.

## Risks
- Revoke wraparound logic must correctly decide whether a log block is older than a revoke entry across circular journal boundaries.
- Recovery requires writes even for read-only mounts unless the block device is read-only; incorrect `ro` handling can either skip required replay or modify disallowed media.
- `sd_log_flush_lock` protects `jd_log_bio` from simultaneous log writes/replays; missing it can corrupt bio ownership.
- Descriptor scanning must distinguish log headers from descriptors and validate metatypes to avoid replaying garbage.
- Failure paths must release journal and inode glocks only when they were acquired.

## Test/Build Signals
- Dirty journal mount tests should log journal head lookup timing, replay range, replay counts, statfs updates, and `jid=N: Done`.
- Cleanly unmounted journals should skip descriptor replay.
- Busy remote journal glock should report `LM_RD_GAVEUP` without treating it as fatal.
- CRC/hash corruption, invalid metadata, or read errors should return `-EIO` and report failed recovery.
