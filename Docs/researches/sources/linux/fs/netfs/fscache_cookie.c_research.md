# Research: sources/linux/fs/netfs/fscache_cookie.c

## Purpose
`fscache_cookie.c` implements FS-Cache data-object cookie lifetime, lookup, invalidation, LRU withdrawal, proc reporting, and reference tracing. A cookie represents one cacheable netfs object within a volume and mediates when cache backends may be accessed.

## Important APIs/Data Structures
- Exports `__fscache_acquire_cookie()`, `__fscache_use_cookie()`, `__fscache_unuse_cookie()`, `__fscache_relinquish_cookie()`, `__fscache_invalidate()`, `fscache_withdraw_cookie()`, `fscache_get_cookie()`, and `fscache_put_cookie()`.
- Global state includes `fscache_cookie_jar`, a 15-bit hash table, `fscache_cookies` proc list, an LRU list/timer/work item, and `fscache_cookie_states`.
- `struct fscache_cookie` state is coordinated by `state`, `flags`, `n_active`, `n_accesses`, `ref`, hash/list links, key/aux data, and backend `cache_priv`.

## Control Flow
Acquisition validates key/aux sizes, allocates a cookie, hashes it under a per-bucket lock, takes a volume reference, and leaves it quiescent. `__fscache_use_cookie()` increments active use and may transition from quiescent to lookup by queueing the cookie worker. The worker runs a state machine: lookup, active prep-to-write, invalidation, LRU discard, withdrawal, relinquish, and dropped. Access gates use `n_accesses` to prevent backend removal while I/O or metadata operations are live. Unuse may place active cache objects on the LRU; the LRU worker later schedules withdrawal when inactive. Relinquish marks final retirement, unhashes, drops volume cookie count, and releases references.

## Dependencies
Depends on `internal.h`, `fscache_wq`, cache backend ops (`lookup_cookie`, `prepare_to_write`, `withdraw_cookie`, `invalidate_cookie`), Linux workqueues, timers, hlist-bl locking, wait vars, tracepoints, and optional proc/stat support.

## Integration Points
Called by netfs clients through public FS-Cache helpers, by cache backends through exported state callbacks such as `fscache_cookie_lookup_negative()` and `fscache_caching_failed()`, and by procfs through `fscache_cookies_seq_ops`.

## Risks
The state machine is concurrency-sensitive: wrong flag ordering can permit I/O after withdrawal or strand waiters. Collision handling waits for relinquished cookies to reach dropped state and can block. LRU withdrawal must not race with renewed use. `ASSERTCMP()` requires `n_active == 0` on relinquish, so misuse by clients can BUG. Invalidation is serialized with access counts but returns early in several states, so backend callback ordering is important.

## Test/Build Signals
Build requires `CONFIG_FSCACHE`; proc output requires `CONFIG_PROC_FS`; stats depend on `CONFIG_FSCACHE_STATS`. Runtime signals include tracepoints, `/proc/fs/netfs/cookies`, cookie LRU counters, invalidation counters, and warnings for duplicate cookies, bad states, and relinquished-cookie use.
