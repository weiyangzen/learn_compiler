# Research: sources/linux/mm/shrinker.c

## Purpose

`shrinker.c` implements registration, lifetime management, deferred scan accounting, memcg-aware tracking, and execution of kernel shrinkers. Shrinkers are callbacks used by reclaim to count and scan reclaimable objects such as inode, dentry, and filesystem caches. The file supports global shrinkers, NUMA-aware shrinkers, memcg-aware shrinkers, and non-slab shrinkers.

## Important APIs and Data Structures

Global state consists of `LIST_HEAD(shrinker_list)` and `DEFINE_MUTEX(shrinker_mutex)`. With `CONFIG_MEMCG`, `shrinker_nr_max` tracks bitmap capacity and `shrinker_idr` maps shrinker IDs to `struct shrinker *`.

Public APIs in this file include `free_shrinker_info()`, `alloc_shrinker_info()`, `set_shrinker_bit()`, `reparent_shrinker_deferred()`, `shrink_slab()`, `shrinker_alloc()`, `shrinker_register()`, and `shrinker_free()`. The core execution helper is `do_shrink_slab()`, which calls `shrinker->count_objects()` and `shrinker->scan_objects()`.

Memcg state is stored in per-node `struct shrinker_info`, which contains an array of `struct shrinker_info_unit *`. Each unit holds a bitmap of active shrinkers and per-shrinker deferred counts indexed by `shrinker_id / SHRINKER_UNIT_BITS` and `shrinker_id % SHRINKER_UNIT_BITS`.

## Control Flow

Dynamic shrinker creation starts with `shrinker_alloc()`, which allocates and names a shrinker, sets flags and default seeks, optionally allocates a memcg ID, and allocates `nr_deferred` storage for non-memcg-aware cases. `shrinker_register()` links the shrinker into `shrinker_list`, creates debugfs files, initializes completion state, and publishes the first refcount. `shrinker_free()` drops the initial reference, waits for active lookups to finish, removes the list entry and debugfs entry under `shrinker_mutex`, removes memcg ID state, frees the debugfs name, and schedules the final object free through RCU.

Global reclaim enters `shrink_slab()`. If reclaim targets a non-root memcg, it dispatches to `shrink_slab_memcg()`. Otherwise it walks `shrinker_list` under RCU, pins each shrinker with `shrinker_try_get()`, drops RCU while running `do_shrink_slab()`, then reacquires RCU before `shrinker_put()`.

`do_shrink_slab()` calculates scan pressure from `freeable`, reclaim priority, previous deferred work, and `shrinker->seeks`. It scans in batches of `shrinker->batch` or `SHRINK_BATCH`, accumulates freed objects, records scanned objects, and stores remaining deferred work capped at twice the current freeable object count.

Memcg-aware reclaim uses a bitmap-driven loop in `shrink_slab_memcg()`. It snapshots a `shrinker_info_unit` under RCU, iterates set bits, finds each shrinker through the IDR, pins it, and invokes `do_shrink_slab()`. If a shrinker reports `SHRINK_EMPTY`, the bit is cleared, a memory barrier pairs with `set_shrinker_bit()`, and the shrinker is retried to avoid losing a concurrent object addition.

## Dependencies

The file depends on memcg APIs, RCU list traversal, IDR allocation, atomic deferred counters, tracepoints from `trace/events/vmscan.h`, shrinker debugfs helpers declared in `internal.h`, and shrinker reference helpers from `linux/shrinker.h`.

## Integration Points

Reclaim code calls `shrink_slab()` to reclaim shrinker-managed objects. Subsystems allocate, initialize callbacks, register, optionally rename through debugfs support, and free shrinkers with the exported APIs. Memcg charging paths call `set_shrinker_bit()` when a memcg gains reclaimable objects. Memcg teardown calls `reparent_shrinker_deferred()` and `free_shrinker_info()` so deferred scan work is not lost.

## Risks

Lifetime is subtle because shrinkers can sleep while scanning but are unregistered concurrently. Correctness depends on RCU, refcounts, and completion ordering. Memcg bitmap clearing must not race with new object additions; the paired barriers in `set_shrinker_bit()` and `shrink_slab_memcg()` are critical. Deferred scan math must avoid excessive scanning while not starving small caches. ID expansion must update all online memcgs and nodes; allocation failure during expansion must leave old state intact. Calling a shrinker with an inappropriate memcg or nid can cause incorrect reclaim or missed reclaim.

## Test and Build Signals

Build coverage should include `CONFIG_MEMCG` enabled and disabled, memcg kmem enabled and disabled, NUMA and non-NUMA shrinkers, and debugfs shrinker support. Runtime signals include slab reclaim under global pressure, memcg reclaim targeting only charged cgroups, shrinker registration/unregistration races under stress, memory-hotplug-like node coverage, shrinker ID expansion when many shrinkers register, and tracepoint output from `mm_shrink_slab_start` and `mm_shrink_slab_end`.
