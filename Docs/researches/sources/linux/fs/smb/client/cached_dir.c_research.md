# Research: sources/linux/fs/smb/client/cached_dir.c

## Purpose
This file manages cached SMB2 directory handles for the CIFS client. It opens directories with leases, reuses valid cached FIDs for path or dentry lookups, invalidates cached handles on lease breaks or reconnects, tracks cached dirent memory, and closes expired handles asynchronously.

## Important APIs/Data Structures
- `open_cached_dir` opens or looks up a cached directory handle for a path.
- `open_cached_dir_by_dentry` finds a valid cached handle by dentry.
- `drop_cached_dir_by_name`, `close_cached_dir`, `close_all_cached_dirs`, `invalidate_all_cached_dirs`, and `cached_dir_lease_break` are lifecycle and invalidation entry points.
- `struct cached_fid` contains path, SMB FID, lease state, dentry, tcon, refcount, work items, dirent cache, and file-all-info.
- `struct cached_fids` owns active and dying lists, a spinlock, count, laundromat work, and aggregate dirent accounting.

## Control Flow
`open_cached_dir` validates mount and tcon state, converts the path to UTF-16, finds or creates a `cached_fid` under `cfid_list_lock`, and returns immediately if the entry has both a lease and timestamp. For new entries it resolves a local dentry, optionally copies a parent lease key, builds a compounded SMB2 create plus query-info request, requires a lease with read caching, stores the returned FID and file info, timestamps the entry, and returns a referenced cached handle. Replayable errors retry through SMB2 replay logic.

Reference release uses `close_cached_dir`, which pairs `kref_put_lock` with `smb2_close_cached_fid`. Lease breaks remove entries from the active list, clear lease validity, and queue work to drop dentries and close on a server-close workqueue. `invalidate_all_cached_dirs` moves all entries to the dying list and schedules the laundromat. The laundromat expires stale entries by `last_access_time`, steals lease references when needed, and queues close work or drops references.

## Dependencies
The file depends on CIFS tcon/session/server state, SMB2 open/query/close helpers, lease parsing, compound send/receive, cifs path conversion, dentries and lookups, workqueues, krefs, spinlocks, atomic accounting, and debug/trace helpers.

## Integration Points
Directory open, readdir, lease-break, reconnect, rmdir, unmount, and proc debug paths use this API. `cifs_debug.c` displays cached directory state and can invalidate all cached dirs through `/proc/fs/cifs/open_dirs` when debugging is enabled.

## Risks
Correctness relies on the invariant that new or lease-owned entries have at least two references when released under lock. Lease state uses `has_lease` plus `time`; partially constructed entries must not be reused. Dentry lifetime is delicate during unmount and async work. Compound-open failures must remove list entries and close references without deadlocking. Global and per-tcon dirent accounting must be decremented exactly once.

## Test/Build Signals
Runtime signals include cache hit by path, cache hit by dentry, open with parent lease key, lease-break invalidation, reconnect invalidation, laundromat expiration, unmount cleanup, rmdir drop, encrypted mounts, replayable errors, and proc display of cached handles and dirent accounting.
