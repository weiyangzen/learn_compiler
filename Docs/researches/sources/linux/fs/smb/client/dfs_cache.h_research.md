# Research: sources/linux/fs/smb/client/dfs_cache.h

## Purpose
`dfs_cache.h` declares the DFS referral cache interface and target-list iterator helpers used by DFS mount, reconnect, refresh, and remount code. It is the public boundary around `dfs_cache.c`, hiding the hash table and internal cache entries while exposing detached target lists and referral extraction APIs.

## Important APIs and Data Structures
- Global exports: `dfscache_wq`, `dfs_cache_ttl`, and `dfscache_proc_ops`.
- Target-list construction macros: `DFS_CACHE_TGT_LIST_INIT(var)` and `DFS_CACHE_TGT_LIST(var)`.
- `struct dfs_cache_tgt_list` contains a target count and list head.
- `struct dfs_cache_tgt_iterator` contains a target UNC name, consumed-path value, and list node.
- Lifecycle APIs: `dfs_cache_init()` and `dfs_cache_destroy()`.
- Lookup/update APIs: `dfs_cache_find()`, `dfs_cache_noreq_find()`, `dfs_cache_noreq_update_tgthint()`, `dfs_cache_get_tgt_referral()`, `dfs_cache_get_tgt_share()`, `dfs_cache_canonical_path()`, `dfs_cache_remount_fs()`, and `dfs_cache_refresh()`.
- Inline iterator helpers: `dfs_cache_get_next_tgt()`, `dfs_cache_get_tgt_iterator()`, `dfs_cache_free_tgts()`, `dfs_cache_get_tgt_name()`, `dfs_cache_get_nr_tgts()`, and `dfs_cache_get_ttl()`.

## Control Flow
Callers typically declare a detached target list with `DFS_CACHE_TGT_LIST(tl)`, pass it to `dfs_cache_find()` or `dfs_cache_noreq_find()`, iterate it with `dfs_cache_get_tgt_iterator()` and `dfs_cache_get_next_tgt()`, then release it with `dfs_cache_free_tgts()`. The iterator list is independent of the internal cache table, so callers can drop cache locks and still walk candidate targets.

Mount code uses the request-capable `dfs_cache_find()` path to populate referrals. Reconnect code often uses `dfs_cache_noreq_find()` to avoid issuing referral requests while a connection is already broken. Once a target works, callers use `dfs_cache_noreq_update_tgthint()` to push that target to the front of future detached lists.

## Dependencies
The header depends on Linux NLS, list, UUID, and CIFS global structures. It uses `struct dfs_info3_param`, `struct cifs_ses`, `struct cifs_sb_info`, and `struct work_struct` from surrounding CIFS and kernel headers.

## Integration Points
`dfs.h` wraps several functions from this header for referral walking. `dfs.c` consumes target lists and target referrals during DFS mount and tree connect. `connect.c` uses the cache workqueue and TTL for tcon refresh scheduling and uses no-request lookup during DFS reconnect. The proc ops are installed by CIFS module initialization code outside this file set.

## Risks
Callers own detached target lists and must always call `dfs_cache_free_tgts()` on all exit paths. `dfs_cache_get_next_tgt()` returns NULL at list end and assumes the iterator belongs to the provided list. Passing non-canonical paths to no-request APIs can miss valid entries because those APIs do not canonicalize or request a refresh. The exported `dfs_cache_ttl` is atomic but represents cache-wide scheduling behavior, so changes affect all DFS tcon refresh cadence.

## Test and Build Signals
Compile tests should cover all users with `CONFIG_CIFS_DFS_UPCALL`. Runtime signals include correct target iteration order, no leaks on early exits after `dfs_cache_find()`, successful cache-only reconnect, correct TTL-based scheduling through `dfs_cache_get_ttl()`, and successful `/proc` registration through `dfscache_proc_ops`.
