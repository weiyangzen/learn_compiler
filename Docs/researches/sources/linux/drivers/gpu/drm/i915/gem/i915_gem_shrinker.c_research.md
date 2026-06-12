# Research: sources/linux/drivers/gpu/drm/i915/gem/i915_gem_shrinker.c

## Purpose
This file implements i915 GEM memory reclaim. It exposes the driver shrinker, OOM and vmap purge notifiers, aggressive shrink-all behavior, and helpers that move objects between shrinkable, purgeable, and unshrinkable states.

## Important APIs/Data Structures
Important APIs are `i915_gem_shrink()`, `i915_gem_shrink_all()`, `i915_gem_driver_register__shrinker()`, `i915_gem_driver_unregister__shrinker()`, `i915_gem_shrinker_taints_mutex()`, `i915_gem_object_make_unshrinkable()`, `__i915_gem_object_make_shrinkable()`, `__i915_gem_object_make_purgeable()`, `i915_gem_object_make_shrinkable()`, and `i915_gem_object_make_purgeable()`. Central state lives in `i915->mm.shrink_list`, `purge_list`, `shrink_count`, `shrink_memory`, and object `mm.shrink_pin`.

## Control Flow
`i915_gem_shrink()` optionally takes a runtime PM wakeref for bound-object reclaim, retires GT requests for active reclaim, then processes purge and shrink lists one object at a time under `obj_lock`. For each candidate it filters by vmap requirement, framebuffer protection, release eligibility, and refcount availability; then it locks the object, unbinds it according to flags, puts pages, optionally invokes backend writeback/shrink hooks, and updates scanned/freed counts.

The registered shrinker reports approximate reclaimable pages and dynamically adjusts the VM batch size. Its scan path first tries bound/unbound reclaim and, when kswapd still needs pages, retries active reclaim plus writeback under runtime PM. OOM and vmap notifiers run more aggressive reclaim and, for vmap purge, also clear inactive GGTT iomaps.

## Dependencies
The file depends on Linux shrinker, OOM, vmap purge notifier, swap availability, runtime PM, GT request retirement, GEM object unbind/locking/page release, and backend `obj->ops->shrink()` callbacks.

## Integration Points
Objects become visible to reclaim through `__i915_gem_object_set_pages()` or TTM LRU adjustment, and are hidden when pinned, released, or made unshrinkable. Shmem and TTM provide backend shrink behavior. PM freeze uses `i915_gem_shrink_all()` and direct `i915_gem_shrink()` calls.

## Risks
The shrinker runs in reclaim contexts and must avoid deadlocks with VM locks and i915 object locks. Lists do not hold object refs, so refcount acquisition under `obj_lock` is essential. Framebuffer skipping avoids visible corruption unless active reclaim is explicitly requested. Shrink-pin accounting must stay balanced or objects may leak on reclaim lists or become reclaimable while pinned.

## Test/Build Signals
Build coverage requires shrinker, OOM notifier, and vmap purge APIs. Runtime signals include memory pressure reclaim, OOM notifier logs, vmap purge events, shrinker list count/memory consistency, and lockdep coverage through `i915_gem_shrinker_taints_mutex()`.
