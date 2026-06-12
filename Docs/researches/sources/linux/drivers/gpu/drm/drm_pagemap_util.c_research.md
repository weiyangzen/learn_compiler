# Research: sources/linux/drivers/gpu/drm/drm_pagemap_util.c

## Purpose

This file provides utility infrastructure around DRM pagemaps: a single-entry pagemap cache, a device-managed shrinker for inactive cached pagemaps, and an owner-group mechanism for devices that share a fast interconnect. It supports the core pagemap file by allowing destroyed-but-cacheable pagemaps to be reused or reclaimed safely.

## Important APIs/Data Structures

The main exported APIs are `drm_pagemap_cache_create_devm()`, `drm_pagemap_cache_lock_lookup()`, `drm_pagemap_cache_unlock_lookup()`, `drm_pagemap_get_from_cache()`, `drm_pagemap_cache_set_pagemap()`, `drm_pagemap_get_from_cache_if_active()`, `drm_pagemap_shrinker_create_devm()`, `drm_pagemap_release_owner()`, and `drm_pagemap_acquire_owner()`. Under `CONFIG_PROVE_LOCKING`, `drm_pagemap_shrinker_might_lock()` is also defined.

`struct drm_pagemap_cache` owns a lookup mutex, spinlock-protected non-refcounted `dpagemap` pointer, shrinker pointer, and `queued` completion used to coordinate inactive pagemap reuse. `struct drm_pagemap_shrinker` holds the DRM device, spinlock, list of inactive pagemaps, atomic count, and the Linux `struct shrinker`. `struct drm_pagemap_owner` is a kref-counted grouping token shared by connected `struct drm_pagemap_peer` instances.

## Control Flow

Cache creation allocates `struct drm_pagemap_cache`, initializes locks and completion, attaches it to the DRM device with `devm_add_action_or_reset()`, and destroys inactive cached pagemaps in `drm_pagemap_cache_fini()`. Lookup is intentionally serialized by `drm_pagemap_cache_lock_lookup()` so a miss and subsequent `drm_pagemap_cache_set_pagemap()` are atomic against other creators.

`drm_pagemap_get_from_cache()` first tries `drm_pagemap_get_unless_zero()` under the cache spinlock. If the cached pagemap is inactive, it waits for the `queued` completion showing the core release path has put it on the shrinker list. It then attempts `drm_pagemap_shrinker_cancel()`. A successful cancel removes the pagemap from the shrinker list, reinitializes it with `drm_pagemap_reinit()`, and reassigns it to the cache; a failed cancel treats it as already being freed and returns `NULL`.

When a live caller creates a new pagemap after a miss, `drm_pagemap_cache_set_pagemap()` installs it, records the back-pointer from pagemap to cache, reinitializes the completion, and warns if it displaced an existing cached pagemap.

The shrinker path starts in `drm_pagemap_shrinker_add()`, called by the core pagemap release path. If `drm_dev_enter()` says the device is still alive and the pagemap has a cache, the pagemap is appended to the shrinker list and the cache completion is signaled. Otherwise it is destroyed directly. Kernel shrink callbacks count inactive pagemaps and free them by clearing the cache pointer and invoking `drm_pagemap_destroy(dpagemap, true)`.

Owner grouping uses `drm_pagemap_acquire_owner()` to scan the owner list and call a driver-supplied symmetric `has_interconnect()` callback. If the new peer has a fast interconnect with all peers in an existing contiguous owner group, it takes that owner's kref and is inserted near that group; otherwise a new owner token is allocated. `drm_pagemap_release_owner()` removes the peer and drops the owner reference.

## Dependencies

This file depends on Linux slab allocation, mutexes, spinlocks, completions, atomic counters, lists, shrinkers, krefs, and device-managed actions. DRM dependencies include `drm_device` liveness through `drm_dev_enter()`/`drm_dev_exit()`, `drm_managed`, `drm_pagemap` public structures, and DRM logging/warning helpers.

It depends on the pagemap core for `drm_pagemap_reinit()`, `drm_pagemap_destroy()`, and `drm_pagemap_get_unless_zero()` semantics. Correctness also depends on caller-side initialization of `struct drm_pagemap_owner_list` and `struct drm_pagemap_peer` links.

## Integration Points

GPU drivers that can cache pagemap providers create a shrinker with `drm_pagemap_shrinker_create_devm()` and one or more caches with `drm_pagemap_cache_create_devm()`. The intended lookup sequence is explicit: lock, try `drm_pagemap_get_from_cache()`, create and set a new pagemap on `NULL`, then unlock.

The core pagemap release path calls `drm_pagemap_shrinker_add()` indirectly from `drm_pagemap_release()`, making this file part of the pagemap lifetime state machine. Interconnect owners produced here can be used by DRM pagemap users to decide whether peer-device pages are local enough for direct or optimized migration.

## Risks

The cache stores a non-refcounted pointer and relies on the lookup mutex, cache spinlock, shrinker list lock, and `queued` completion ordering. Missing the documented lock around lookup/set can create duplicate pagemaps or stale pointer races. A cached inactive pagemap is only reusable after it has been queued to the shrinker; callers interrupted while waiting receive an error pointer.

Shrinker cancellation is inherently racy with reclaim. If `drm_pagemap_shrinker_cancel()` fails, the cache pointer is cleared and the caller must create a fresh pagemap. Destroy callbacks may run from reclaim-like contexts, so providers must respect the `is_atomic_or_reclaim` argument passed by `drm_pagemap_destroy()`.

Owner grouping assumes the `has_interconnect()` predicate is symmetric and stable while the owner-list mutex is held. If the predicate is not transitive, the file's contiguous group heuristic can produce owner sets that surprise higher layers.

## Test/Build Signals

Build signals include availability of the modern shrinker API, `drm_dev_enter()` liveness helpers, and pagemap symbols. `CONFIG_PROVE_LOCKING` builds should compile the lockdep-only helper and can expose lock-order issues around shrinker addition.

Runtime signals include successful cache hit reuse after a pagemap is released, fresh pagemap creation after shrinker reclaim, no warnings from displacing an active cache entry, no leaked shrinker count at devres teardown, and stable owner kref behavior when peers are acquired and released.
