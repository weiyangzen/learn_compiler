# Research: sources/linux/drivers/gpu/drm/i915/i915_vma_resource.h

## Purpose
This header defines the VMA resource snapshot used to carry enough information from a live VMA bind to a later unbind, including pages, page sizes, backend ops, address range, guard size, and async dependency state.

## Important APIs/Data Structures
- `struct i915_page_sizes` records physical sg-entry page-size masks and GTT page-size capabilities.
- `struct i915_vma_bindinfo` stores async bind-only page table inputs, read-only state, lmem state, and optional refcounted sg table.
- `struct i915_vma_resource` embeds the unbind dma-fence, hold count, work item, software fence chain, interval-tree node, VM pointer, bind metadata, backend ops, range fields, and async flags.
- Reference helpers: `i915_vma_resource_get()` and `i915_vma_resource_put()`.
- Init/fini helpers: `i915_vma_resource_init()`, `i915_vma_resource_fini()`, `__i915_vma_resource_init()`.
- Dependency API declarations for sync, await, and drain-all behavior.

## Control Flow
Callers allocate a resource, initialize it from a VMA while the relevant state is stable, hand it to bind/unbind paths, and then use fence references to keep it alive until unbind completes. `i915_vma_resource_init()` snapshots pages and range fields, optionally gets a refcounted sg table, and records backend operations. `i915_vma_resource_fini()` expects the initial hold to remain and releases per-resource software-fence and sg-table state.

## Dependencies
- DMA fences, refcounts, workqueues, and spinlocks from the kernel.
- `i915_sw_fence` for bind/unbind dependency chains.
- `i915_scatterlist` and `i915_refct_sgt` for delayed object destruction.
- `intel_runtime_pm` for wakeref fields.
- `intel_memory_region` is conditionally stored for error capture builds.

## Integration Points
- `i915_vma.c` snapshots live VMA state into this structure before async bind/unbind.
- Address-space backends consume `ops`, `private`, `start`, `node_size`, `vma_size`, `page_sizes_gtt`, and `bound_flags`.
- Error capture can use the stored memory region when `CONFIG_DRM_I915_CAPTURE_ERROR` is enabled.
- VM pending-unbind tracking uses `rb` and `__subtree_last` from this struct.

## Risks
- `vm` is intentionally non-refcounted and cleared after unbind, so users must rely on fence ordering and VM teardown drains.
- `bi.pages` may point into object state unless `pages_rsgt` protects delayed destruction.
- The resource combines bind-only and unbind-only fields; stale fields after bind completion can mislead backend code if reused incorrectly.
- Fini assumes `hold_count == 1`, so pairing hold/unhold calls is essential.

## Test/Build Signals
- `GEM_BUG_ON` in `i915_vma_resource_fini()` validates hold count discipline.
- Conditional compilation around capture-error state verifies both smaller and richer resource layouts.
- Header comments serve as important lifecycle documentation for async bind/unbind maintainers.
