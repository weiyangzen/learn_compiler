# Research: sources/linux/fs/mbcache.c

## Purpose
`mbcache.c` implements a reusable metadata block cache used by filesystems such as ext2 and ext4 for extended attribute block/value deduplication. It is a fixed-size-hash key/value cache where keys are not unique but key/value pairs are expected to identify unique entries.

## Important APIs and Data Structures
The primary object is `struct mb_cache`, containing hash buckets, bucket sizing, maximum entry count, an LRU-like list, entry count, shrinker, and background shrink work. Entry objects are `struct mb_cache_entry` from `<linux/mbcache.h>`, allocated from the `mb_entry_cache` slab.

Exported APIs are `mb_cache_entry_create()`, `__mb_cache_entry_free()`, `mb_cache_entry_wait_unused()`, `mb_cache_entry_find_first()`, `mb_cache_entry_find_next()`, `mb_cache_entry_get()`, `mb_cache_entry_delete_or_get()`, `mb_cache_entry_touch()`, `mb_cache_create()`, and `mb_cache_destroy()`.

## Control Flow
`mb_cache_create()` allocates the cache, initializes hash buckets and the LRU list, allocates/registers a shrinker, and sets up background reclaim work. `mb_cache_entry_create()` optionally schedules or performs reclaim, allocates an entry with two references, checks the hash chain for a duplicate key/value pair under bucket lock, inserts the entry into both hash and list, increments the count, then drops the setup reference.

Lookup uses `__entry_find()` for reusable entries by key and `mb_cache_entry_get()` for exact key/value matches, both taking references only if the refcount is nonzero. `mb_cache_entry_delete_or_get()` removes an unused exact entry by atomically changing refcount 2 to 0, or returns a referenced busy entry. Shrinking walks the list, gives referenced entries another pass, and frees unreferenced entries.

## Dependencies
This file depends on spinlocks, bit-lock hlist buckets, slab allocation, workqueues, shrinkers, scheduler rescheduling, and the public mbcache entry API from `<linux/mbcache.h>`. It exports symbols for filesystem modules.

## Integration Points
Filesystems create a cache with `mb_cache_create()`, insert dedup candidates by hash/value, iterate reusable entries for a key to compare real data, touch entries after hits, delete entries during block/value removal, and destroy caches at unmount/module teardown. The shrinker integrates with global memory pressure.

## Risks
Reference-count transitions are subtle. Creation uses two refs to avoid locking-order problems between list lock and hash bucket bit locks. Deletion relies on the invariant that key/value pairs are unique and that refcount 2 means only hash plus caller references. Cache destruction assumes callers have stopped all external access. Shrinker list movement under contention may repeatedly skip busy or recently referenced entries.

## Test and Build Signals
Build signals include exported symbol availability and successful `KMEM_CACHE(mb_cache_entry)` creation at module init. Runtime tests should cover duplicate insertion returning `-EBUSY`, lookup iteration across hash collisions, exact get/delete races, reusable versus non-reusable entries, memory pressure shrinker scans, cache destruction with no leaked busy entries, and ext2/ext4 xattr dedup behavior.
