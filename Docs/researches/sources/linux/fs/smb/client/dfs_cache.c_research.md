# Research: sources/linux/fs/smb/client/dfs_cache.c

## Purpose
`dfs_cache.c` implements the in-kernel DFS referral cache for the SMB client. It canonicalizes DFS paths, stores referral metadata and target lists, serves cache lookups for mount and reconnect code, refreshes expired entries through IPC referral requests, exposes `/proc` inspection and clearing, and periodically refreshes referrals associated with DFS tcons.

## Important APIs and Data Structures
- Public lifecycle: `dfs_cache_init()` and `dfs_cache_destroy()`.
- Public lookup/update: `dfs_cache_find()`, `dfs_cache_noreq_find()`, `dfs_cache_noreq_update_tgthint()`, `dfs_cache_get_tgt_referral()`, `dfs_cache_get_tgt_share()`, `dfs_cache_canonical_path()`, `dfs_cache_remount_fs()`, and `dfs_cache_refresh()`.
- `/proc` integration: `dfscache_proc_ops`, `dfscache_proc_show()`, and `dfscache_proc_write()`.
- Internal cache types: `struct cache_entry` stores path, referral flags, TTL/expiry, server type, consumed path length, target list, and target hint. `struct cache_dfs_tgt` stores one target name and consumed-path value.
- Global state: `cache_slab`, `dfscache_wq`, `dfs_cache_ttl`, `cache_cp`, `cache_count`, `cache_htable[512]`, and `htable_rw_lock`.

## Control Flow
Initialization creates the DFS workqueue, kmem cache, hash buckets, default TTL, and canonical charset. Lookup starts in `dfs_cache_find()`, which canonicalizes the caller path and calls `cache_refresh_path()`. That helper takes a read lock, checks `lookup_cache_entry()`, returns a live entry if not expired, or drops the lock and asks the server for a referral through `get_dfs_referral()`. It then reacquires the hash table write lock, rechecks for races, and either updates or inserts a cache entry before downgrading to a read lock for caller-side extraction.

Path lookup hashes case-folded Unicode characters with `cache_entry_hash()` and supports prefix matching for paths under a cached DFS root or link. `copy_ref_data()` normalizes TTL to at least two minutes, copies referral flags, stores each target, and preserves a target hint when updating. `get_targets()` exports a detached iterator list, placing the hinted target first.

`dfs_cache_noreq_find()` and `dfs_cache_noreq_update_tgthint()` are cache-only helpers used during reconnect, where issuing network requests could deadlock or be impossible. `dfs_cache_get_tgt_referral()` reconstructs a `dfs_info3_param` for one iterator. `dfs_cache_get_tgt_share()` parses a target UNC into a tree name plus merged target/referral prefix path.

Refresh work runs from `dfs_cache_refresh()`. It refreshes DFS root sessions in `tcon->dfs_ses_list`, refreshes the tcon referral, and reschedules itself based on the global cache TTL. Forced refresh through `dfs_cache_remount_fs()` disables serverino, forces prefix-path behavior, refreshes referrals, and may signal reconnect if new targets no longer match the current tcon.

## Dependencies
The file depends on Linux hash, time, slab, procfs, NLS, UUID, and workqueue APIs. CIFS dependencies include DFS referral operations (`server->ops->get_dfs_refer`), SMB2 structures, CIFS path conversion, DNS resolution for target/share comparison, DFS helpers from `dfs.h`, and connection signaling from `connect.c`.

## Integration Points
Mount-time DFS traversal in `dfs.c` uses `dfs_cache_find()` and target-list iterators. DFS reconnect in `connect.c` uses cache-only lookup and target-hint updates. `dfs_cache_refresh()` is scheduled by DFS tcons after mount and by multiuser constructed tcons. `dfs_cache_remount_fs()` plugs into remount logic to force referral refresh. `/proc/fs/cifs/dfscache` uses `dfscache_proc_ops` for diagnostics and manual cache clearing.

## Risks
The main risks are lock ordering with `htable_rw_lock` and session reconnect paths, stale or incorrect target hints, path canonicalization mismatches across charsets, prefix lookup errors, and memory ownership of referral strings moved from `dfs_info3_param` into cache entries. Cache refresh intentionally drops locks before network I/O; the recheck path must remain correct under concurrent insert/update. `target_share_equal()` treats DNS resolution failure as a match to avoid false reconnects, which favors availability over strict target verification.

## Test and Build Signals
Build signals require `CONFIG_CIFS_DFS_UPCALL` and procfs support for `/proc` operations. Runtime tests should mount DFS roots and links, inspect and clear `/proc/fs/cifs/dfscache`, verify target hint ordering after failover, force TTL expiry, run remount refresh, exercise no-request reconnect lookup, and test canonical path behavior with case-insensitive names and non-default iocharsets.
