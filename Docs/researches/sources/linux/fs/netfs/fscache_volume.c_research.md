# Research: sources/linux/fs/netfs/fscache_volume.c

## Purpose
`fscache_volume.c` manages FS-Cache volume cookies, which group data-object cookies for one netfs volume against a selected cache. It handles volume allocation, hashing, backend acquisition, reference lifetime, withdrawal, relinquish, and proc reporting.

## Important APIs/Data Structures
- Exports `fscache_try_get_volume()`, `fscache_end_volume_access()`, `__fscache_acquire_volume()`, `fscache_put_volume()`, `__fscache_relinquish_volume()`, and `fscache_withdraw_volume()`.
- Internal APIs include `fscache_get_volume()`, `fscache_begin_volume_access()`, and `fscache_create_volume()`.
- State uses a 10-bit hash table, global `fscache_volumes` list, per-volume `ref`, `n_accesses`, `n_cookies`, flags, key/coherency data, backend `cache_priv`, and selected `struct fscache_cache`.

## Control Flow
Acquire looks up a cache, allocates a flexible volume with coherency data, builds a length-prefixed padded key, hashes it, and schedules backend volume acquisition. Collision handling waits when a matching relinquished volume is still pending. `fscache_create_volume()` pins cache access and schedules work to call `cache->ops->acquire_volume()`, optionally waiting for completion. Access begin/end pins live cache use through `n_accesses`. Reference drop eventually frees backend state, unlinks proc entries, unhashes, drops cache volume counts, and releases the cache. Relinquish marks final state and updates coherency/invalidate flags before dropping the caller reference. Withdrawal decrements the artificial access pin and waits for active accesses to drain.

## Dependencies
Depends on `internal.h`, cache lookup/lifetime APIs, `fscache_addremove_sem`, workqueues, hlist-bl locking, wait bits, tracepoints, and optional proc/stats support.

## Integration Points
Called by netfs FS-Cache volume acquisition wrappers and by cookie lookup paths that lazily create volumes before object lookup. Procfs uses `fscache_volumes_seq_ops` to list live volumes.

## Risks
Volume hashing and collision waits are concurrency-sensitive. Access pinning must match cache withdrawal ordering or backend state can be freed while in use. Source contains a duplicated `return ERR_PTR(-ENOMEM);` in `__fscache_acquire_volume()`, harmless but a maintenance/build-noise signal. Cache creation failures leave `cache_priv` unset, forcing cookies back to quiescent behavior.

## Test/Build Signals
Build requires FS-Cache cache APIs and backend ops. Runtime signals include `/proc/fs/netfs/volumes`, volume collision/nomem counters, cache acquire traces, and absence of stuck `FSCACHE_VOLUME_CREATING` waiters during backend failures.
