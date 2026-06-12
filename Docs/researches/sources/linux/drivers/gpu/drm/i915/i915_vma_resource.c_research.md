# Research: sources/linux/drivers/gpu/drm/i915/i915_vma_resource.c

## Purpose
This file implements snapshotted VMA resource handling for async unbind and bind dependency ordering. It wraps VMA unbind work in a dma-fence, tracks pending unbind ranges in a per-VM interval tree, and lets future binds either wait for or await overlapping unbind fences.

## Important APIs/Data Structures
- Slab allocation: `i915_vma_resource_alloc()`, `i915_vma_resource_free()`.
- Fence operations: `unbind_fence_ops`, `unbind_fence_release()`, `i915_vma_resource_hold()`, `i915_vma_resource_unhold()`.
- Async work: `i915_vma_resource_unbind_work()`, `i915_vma_resource_fence_notify()`, `i915_vma_resource_unbind()`.
- Initialization: `__i915_vma_resource_init()`.
- Range dependency helpers: `i915_vma_resource_bind_dep_sync()`, `i915_vma_resource_bind_dep_await()`, `i915_vma_resource_bind_dep_sync_all()`.
- Interval-tree macros define pending-unbind ranges with guard pages included.

## Control Flow
A VMA resource is initialized with one hold that prevents its unbind fence from signaling. When unbind is scheduled, the resource may take a runtime-PM wakeref, inserts itself into `vm->pending_unbind` if dependency fences remain, commits its software fence, and returns the dma-fence to the caller. Once dependencies complete, the notifier either runs unbind immediately or queues work; the worker calls backend `unbind_vma()`, releases the hold, signals the dma-fence, removes the interval-tree node, drops wakerefs and refcounted sg tables, then frees through RCU after fence release.

## Dependencies
- `i915_sw_fence` for dependency aggregation and notifications.
- `dma_fence` for externally visible completion.
- Per-VM mutex and `pending_unbind` interval tree for range serialization.
- Runtime PM for global-bind unbinds requiring device access.
- Backend `i915_vma_ops->unbind_vma()` supplied by the address-space implementation.

## Integration Points
- `i915_vma_bind()` calls dependency sync/await before programming new PTEs over a range.
- `__i915_vma_evict()` publishes resources through `i915_vma_resource_unbind()`.
- VM destruction calls `i915_vma_resource_bind_dep_sync_all()` to drain pending unbinds without holding `vm->mutex` during waits.
- Cache-coloring VMs expand dependency ranges by one page to cover color-adjusted conflicts.

## Risks
- Waiting for pending unbinds while holding `vm->mutex` can block worker threads that need the same mutex; `sync_all` deliberately drops the lock around waits.
- Fence signaling is in a dma-fence critical path, so allocation and wakeref acquisition must be avoided at signal time.
- Interval-tree range calculations include guard pages; off-by-one errors can permit overlapping PTE rewrites.
- Async cleanup relies on RCU and fence references, making double-put and premature free bugs subtle.

## Test/Build Signals
- Lockdep, `might_sleep()`, and `might_alloc()` annotations document expected calling contexts.
- Module init creates the `i915_vma_resource` slab cache and fails with `-ENOMEM` on allocation-cache setup failure.
- `GEM_BUG_ON` and refcount checks in fini paths validate lifecycle assumptions.
