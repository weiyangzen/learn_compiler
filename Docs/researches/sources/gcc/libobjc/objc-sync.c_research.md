# Research: sources/gcc/libobjc/objc-sync.c

## Purpose
`objc-sync.c` implements the runtime support behind Objective-C `@synchronized`. It maps objects to recursive locks using striped lock pools and optionally accelerates same-thread recursive locking with thread-local cache entries.

## Important APIs/Data Structures
Public entry points are `objc_sync_enter` and `objc_sync_exit`; private startup is `__objc_sync_init`. The main internal structure is `struct lock_node`, which stores the next pointer, the recursive mutex, `usage_count`, associated `object`, and `recursive_usage_count`. Global state includes `sync_pool_protection_locks`, `sync_pool_array`, and optionally thread-local `lock_cache` with `SYNC_CACHE_SIZE` slots.

## Control Flow
Initialization allocates a protection mutex and one preallocated lock node per hash pool. `objc_sync_enter` first handles `nil`, then optionally scans the TLS cache to detect recursive reentry by the current thread; failing that, it hashes the object, locks the pool, finds or creates a node, increments `usage_count`, unlocks the pool, caches the node if possible, and locks the node mutex. `objc_sync_exit` mirrors that logic: it prefers the TLS cache, decrements `recursive_usage_count` for cached recursive exits, otherwise decrements pool `usage_count`, conditionally clears `object` under GC builds, unlocks the node mutex, and removes the cache entry.

## Dependencies
The file depends on base Objective-C types from `objc/objc-sync.h`, memory helpers from `objc/runtime.h`, mutex primitives from `objc/thr.h`, and the private startup declaration from `objc-private/objc-sync.h`. Build-time behavior is conditioned by `HAVE_TLS` and `OBJC_WITH_GC`.

## Integration Points
`init.c` calls `__objc_sync_init()` during first runtime setup, and compiler-generated `@synchronized` code is documented in `objc/objc-sync.h` to enter through `objc_sync_enter`/`objc_sync_exit`. The GC configuration from `configure.ac` and `memory.c` changes whether unlocked nodes retain object pointers.

## Risks
Correctness depends on subtle coordination between pool locks, node locks, and the optional TLS cache. The implementation intentionally allows a node to be reassigned to a different object after pool unlock and before final node unlock, which is safe by design but easy to misread or break during maintenance. Cache overflow also silently drops back to slower full-pool searches.

## Test/Build Signals
A healthy build must support mutex primitives and, when available, TLS. Runtime validation includes safe `nil` handling, correct recursive same-thread locking/unlocking, object-to-lock stability under contention, and `OBJC_SYNC_NOT_OWNING_THREAD_ERROR` on unmatched exits rather than deadlock or corruption.
