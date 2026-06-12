# Research: sources/linux/fs/gfs2/log.h

## Purpose
`log.h` declares the public interface for GFS2 log reservation, flushing, AIL draining, revoke handling, ordered inode tracking, log header writing, and the `gfs2_logd` thread. It is the shared contract between transaction code, log operations, metadata I/O, recovery, mount, quota/statfs, and glock paths.

## Important APIs/Data Structures
- `GFS2_LOG_FLUSH_MIN_BLOCKS`: minimum journal blocks reserved for a flush, accounting for revokes and headers.
- `gfs2_ordered_add_inode`: inline helper that adds non-jdata inodes to `sd_log_ordered` when ordered mode is enabled.
- `gfs2_ordered_del_inode`: removes an inode from ordered write tracking.
- `gfs2_log_try_reserve`, `gfs2_log_reserve`, `gfs2_log_release`, `gfs2_log_release_revokes`: journal block/revoke reservation API.
- `gfs2_log_flush`, `gfs2_log_commit`, `gfs2_ail1_flush`, `gfs2_ail_drain`: commit and flush entry points.
- `gfs2_write_log_header`: low-level journal header write API used by both normal flushing and recovery.
- `gfs2_add_revoke`, `gfs2_glock_remove_revoke`, `gfs2_flush_revokes`: revoke lifecycle API.

## Control Flow
Callers reserve log space before transactions, commit transactions with `gfs2_log_commit`, and request flushes through `gfs2_log_flush` or by waking `gfs2_logd`. Ordered data paths call `gfs2_ordered_add_inode`; later `log.c` writes/waits those mappings during flush. Metadata invalidation paths call `gfs2_remove_from_journal` and revoke helpers to keep stale blocks from replaying.

## Dependencies
The header includes Linux list, spinlock, and writeback types plus GFS2 `incore.h` and `inode.h`. It assumes definitions of `struct gfs2_sbd`, `struct gfs2_inode`, `struct gfs2_trans`, `struct gfs2_glock`, `struct gfs2_jdesc`, and `struct gfs2_bufdata`.

## Integration Points
- Included by `log.c`, `lops.c`, `meta_io.c`, `ops_fstype.c`, `quota.c`, and `recovery.c`.
- Defines the ordered-data hook used by file and inode paths outside this subset.
- The log-header API is shared with recovery to mark journals clean after replay.

## Risks
- `gfs2_ordered_add_inode` relies on double-checked `list_empty` around `sd_ordered_lock`; misuse outside inode lifetime rules can corrupt ordered tracking.
- Reservation APIs have lock preconditions: `gfs2_log_try_reserve` expects flush-lock context for revoke accounting, while `gfs2_log_reserve` must not hold it.
- Flush flags and revoke accounting are tightly coupled to the constants exposed here.

## Test/Build Signals
- Header build errors will appear broadly because many GFS2 files include it.
- Ordered-mode tests should show inodes entering and leaving `sd_log_ordered`.
- Journal pressure tests should exercise reserve/release and logd wakeups through this interface.
