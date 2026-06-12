# Research: sources/linux/drivers/md/dm-pcache/cache.c

## Purpose
`cache.c` implements the main pcache cache lifecycle and persistent cache-info metadata handling. It initializes cache segments, metadata tails, request-key trees, per-CPU data heads, writeback, and garbage collection.

## Important APIs/Data Structures
The file defines global `struct kmem_cache *key_cache` and public functions `pcache_cache_start()`, `pcache_cache_stop()`, `pcache_cache_init()`, `pcache_cache_exit()`, `pcache_cache_set_gc_percent()`, `cache_pos_encode()`, `cache_pos_decode()`, and `cache_get_wq()`. It operates on `struct pcache_cache`, `struct pcache_cache_info`, `struct pcache_cache_pos`, and `struct pcache_cache_options`.

## Control Flow
Module init creates the cache-key slab. Per-target start allocates segment arrays and bitmaps, initializes locks and delayed work, locates or creates persistent `cache_info`, initializes cache segments, decodes or creates key/dirty tails, creates request-key trees and ksets, replays persisted keys, starts writeback, marks initialization done, writes cache info, and queues garbage collection. Stop flushes pending ksets, cancels GC, flushes clean work, exits writeback, destroys request-key structures, and frees segment state.

## Dependencies
This file depends on persistent-memory metadata helpers from `pcache_internal.h`, cache-device mappings from `cache_dev.h`, backing-device state from `backing_dev.h`, segment helpers declared in `cache.h`, workqueues through `dm_pcache`, CRC and flush primitives, per-CPU allocation, bitmaps, and mutex/spinlock primitives.

## Integration Points
`dm_pcache` target startup calls `pcache_cache_start()` after cache and backing devices are available. `cache_key.c`, `cache_req.c`, `cache_gc.c`, and writeback code consume the initialized trees, ksets, tails, work items, and segment map. Persistent cache-info and tail positions are stored inside the DAX cache-device layout defined by `cache_dev.h` and `cache.h`.

## Risks
The source shown contains a duplicated local declaration line in `cache_segs_init()` (`bool new_cache = ...` twice), which is a compile-time error in C if present exactly as listed. Startup has many partial-initialization paths; each failure must release only initialized resources. Persistent option validation rejects data-CRC mismatches but cache-mode changes on existing cache need careful semantics. Segment chain reconstruction depends on valid `next_seg` metadata.

## Test/Build Signals
Build should catch the duplicated declaration. Runtime signals include successful cache-info formatting/reload, key and dirty tail encode/decode, replay of persisted ksets, GC work queued after start, writeback initialized, and clean teardown after `pcache_cache_stop()`.
