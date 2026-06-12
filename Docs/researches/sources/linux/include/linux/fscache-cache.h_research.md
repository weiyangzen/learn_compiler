# Research: sources/linux/include/linux/fscache-cache.h

## Purpose
`fscache-cache.h` defines the backing-cache provider side of FS-Cache, complementing the network-filesystem consumer API.

## Important APIs/Data Structures
`enum fscache_cache_state` tracks cache lifecycle from not-present through active, I/O error, and withdrawn. `struct fscache_cache` stores provider ops, list link, private data, references, volume/access/object counters, debug id, state, and name. `struct fscache_cache_ops` provides volume acquisition/freeing, cookie lookup/withdraw/resize/invalidate, operation begin, and write preparation. Helpers include cache add/withdraw, volume/cookie refcounting, operation waiting, `fscache_cookie_state()`, `fscache_get_key()`, `fscache_count_object()`, and statistics macros.

## Control Flow
A cache provider registers a cache and ops, acquires volumes/cookies for netfs requests, services operations, then withdraws objects and waits for object counts to drain.

## Dependencies
It includes `linux/fscache.h` and depends on workqueues, wait queues, semaphores, atomics, and netfs cache resources.

## Integration Points
CacheFiles and other FS-Cache backends implement this interface; netfs code reaches it indirectly through cookies and cache resources.

## Risks
State ordering uses acquire semantics; incorrect transitions can race object teardown. Object counting must balance to let cache withdrawal complete.

## Test/Build Signals
`CONFIG_FSCACHE` and `CONFIG_FSCACHE_STATS` builds, cache mount/withdraw tests, netfs cached reads/writes, and I/O error injection are key signals.
