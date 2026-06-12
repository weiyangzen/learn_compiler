# Research: sources/linux/drivers/gpu/drm/i915/i915_gem_ww.c

## Purpose
This file implements i915's helper wrapper around DRM reservation wound/wait locking for GEM objects. It tracks objects locked in one ww transaction and centralizes deadlock backoff.

## Important APIs/Data Structures
- `struct i915_gem_ww_ctx` contains a `ww_acquire_ctx`, list of locked objects, a contended object pointer, and an interruptible flag.
- `i915_gem_ww_ctx_init()` initializes the acquire context and locked-object list.
- `i915_gem_ww_ctx_fini()` unlocks all tracked objects and finalizes the acquire context.
- `i915_gem_ww_ctx_backoff()` handles `-EDEADLK` by unlocking all objects and taking the contended reservation lock slowly.
- `i915_gem_ww_unlock_single()` removes and unlocks one object from the ww list.

## Control Flow
Callers initialize a ww context, attempt to lock objects, and on deadlock set `ww->contended` through lower-level object locking. Backoff validates the contended pointer, unlocks all previously acquired objects, then calls `dma_resv_lock_slow_interruptible()` or `dma_resv_lock_slow()` based on `ww->intr`. If slow locking succeeds, the contended object is added to the tracked list; otherwise its reference is dropped. Finalization unlocks every object still on the list and warns if a contended object remains.

## Dependencies
The file depends on Linux/DRM dma-resv ww locking, `reservation_ww_class`, GEM object unlock/put helpers, and the object `obj_link` list node used for ww tracking.

## Integration Points
GEM object locking, GGTT pinning, eviction, and execbuf-style multi-object operations use this helper to avoid AB/BA deadlocks. The `for_i915_gem_ww` macro in the header wraps retry loops around these functions.

## Risks
Every object added to `obj_list` carries a reference that must be paired with unlock/put. Missing `i915_gem_ww_ctx_fini()` leaks locks and references. Backoff assumes `ww->contended` is valid and referenced; incorrect lower-level locking integration can produce warnings or invalid unlocks.

## Test/Build Signals
Build coverage validates dma-resv API use. Runtime signals include lockdep-clean multi-object pin/evict paths, successful interruptible backoff, and no leaked object references after error paths.
