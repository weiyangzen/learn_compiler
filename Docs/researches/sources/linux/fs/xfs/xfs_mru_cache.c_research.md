# Research: sources/linux/fs/xfs/xfs_mru_cache.c

## Purpose
`xfs_mru_cache.c` implements a keyed, timed MRU cache with grouped expiration. It stores client elements in a radix tree for lookup and in rotating time-bucket lists for efficient inactivity-based reaping.

## Important APIs/Data Structures
`struct xfs_mru_cache` contains the radix-tree store, list array, reap list, spinlock, group count/time, LRU group index, time zero, client free callback, delayed work, queue state, and client data pointer. Public APIs are global workqueue init/uninit, cache create/destroy, insert, remove, delete, lookup, and done. Internal helpers include `_xfs_mru_cache_migrate`, `_xfs_mru_cache_list_insert`, `_xfs_mru_cache_clear_reap_list`, and `_xfs_mru_cache_reap`.

## Control Flow
Creation validates lifetime/group/free-callback inputs, computes group time in jiffies, allocates one extra list bucket, initializes the radix tree and delayed work, and returns the cache. Insert preloads the radix tree, initializes the element, stores it by key, and appends it to the current MRU bucket after migrating stale buckets. Lookup takes the spinlock, finds the element, moves it to the current MRU bucket, and returns with the lock still held. Reaping migrates expired buckets to `reap_list`, deletes them from the radix tree, drops the lock to run client free callbacks, and reschedules delayed work for the next expiration. Destroy cancels work, migrates all items into the reap list, frees them, and releases cache storage.

## Dependencies
The file depends on `xfs_platform.h`, Linux radix trees, list APIs, spinlocks, jiffies, delayed work, workqueues, and client-provided free callbacks. It uses XFS allocation wrappers such as `kzalloc_obj` and `kzalloc`.

## Integration Points
Per-mount filestream allocation state can use this cache through `struct xfs_mount::m_filestream`. Global `xfs_mru_cache_init` and `xfs_mru_cache_uninit` must align with XFS module lifecycle. Client free callbacks own conversion from `struct xfs_mru_cache_elem` to their containing object.

## Risks
The successful lookup lock handoff is easy to misuse; callers must not sleep and must call `xfs_mru_cache_done`. `xfs_mru_cache_insert` frees the element on failure, so callers must not free it again. Delayed reaping depends on jiffies grouping, so element lifetime is approximate and can extend up to roughly one group interval. Duplicate insertion of the same embedded element can corrupt lists.

## Test/Build Signals
Build signals include sparse lock annotations around `_xfs_mru_cache_clear_reap_list`, lookup, and done. Runtime tests should cover invalid create arguments, radix insertion failure cleanup, touch-on-lookup migration, delayed expiration, explicit remove/delete, destroy flushing with no running reaper, and callback invocation counts.
