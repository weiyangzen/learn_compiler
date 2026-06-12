# Research: sources/linux/include/drm/drm_gpuvm.h

## Purpose
`drm_gpuvm.h` declares the DRM GPU virtual address manager. It provides common tracking for GPU VA mappings, their backing GEM objects, reservation locking, eviction validation, and split/merge mapping operations so drivers do not need to hand-roll VA interval management.

## Important APIs/Data Structures
- `struct drm_gpuva` represents one GPU VA mapping with VM pointer, backing `drm_gpuvm_bo`, flags, VA range, GEM object/offset, and rb-tree/list nodes.
- `struct drm_gpuvm` owns the VA space bounds, rb-tree/list of mappings, reference count, reserved kernel node, operations, common reservation object, external object list, evict list, and deferred BO cleanup list.
- `struct drm_gpuvm_bo` binds a `drm_gpuvm` to one `drm_gem_object`, tracks all GPUVAs using that object, and participates in GEM, extobj, evict, and deferred cleanup lists.
- `struct drm_gpuvm_exec` wraps `drm_exec` for locking the GPUVM reservation and related GEM objects.
- `struct drm_gpuva_op` and `struct drm_gpuva_ops` describe generated map, remap, unmap, prefetch, and driver-defined operations.
- `struct drm_gpuvm_ops` supplies driver callbacks for VM/operation/BO allocation, validation, and split/merge steps.

## Control Flow
Drivers initialize a VM with `drm_gpuvm_init()`, including the VA bounds, reserved kernel range, reservation object, flags, and callbacks. Mappings are inserted, removed, linked to VM BOs, invalidated, and located through rb-tree-backed helpers. Higher-level map/unmap paths can ask `drm_gpuvm_sm_map_ops_create()` or `drm_gpuvm_sm_unmap_ops_create()` to generate a list of operations; drivers either process those lists themselves or use `drm_gpuvm_sm_map()`/`drm_gpuvm_sm_unmap()` to call their `sm_step_*` callbacks. Execution paths use `drm_gpuvm_exec_lock*()` to lock reservations, validate evicted BOs, add fences, then `drm_exec_fini()` through `drm_gpuvm_exec_unlock()`.

## Dependencies
The header includes Linux DMA reservation, list/llist, rb-tree, and types, plus `drm_device.h`, `drm_gem.h`, and `drm_exec.h`. It also depends on GEM gpuva list helpers and reservation APIs referenced by macros and inline functions.

## Integration Points
It integrates with GEM object lifetimes, GEM reservation locks, eviction/validation in memory managers such as TTM, atomic or fence-signalling paths through `DRM_GPUVM_IMMEDIATE_MODE`, and driver-specific page table programming through split/merge callbacks. It provides the natural VA-side companion for SVM/page management helpers such as `drm_gpusvm.h`.

## Risks
Locking mode matters. `DRM_GPUVM_RESV_PROTECTED` assumes external protection by the GPUVM reservation, while immediate mode switches GEM gpuva list protection to `gpuva.lock`. Iterator macros are not all removal-safe. Split/remap operations hand drivers old mapping state so driver-specific embedded data can be preserved, but incorrect callback handling can leak mappings or leave page tables inconsistent. Deferred BO cleanup must be drained, and eviction state is protected by the GEM reservation lock.

## Test/Build Signals
Build success requires DRM GEM, `drm_exec`, DMA reservation, rb-tree/list, and kref support. Tests should exercise overlapping map/unmap split generation, remap unmap-range calculation, VA lookup boundaries, external-object and evict-list locking, deferred BO cleanup, fence addition to private and external objects, and validation callbacks for evicted objects.
