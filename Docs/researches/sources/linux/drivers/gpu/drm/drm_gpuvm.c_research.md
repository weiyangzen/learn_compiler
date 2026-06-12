# Research: sources/linux/drivers/gpu/drm/drm_gpuvm.c

## Purpose

`drm_gpuvm.c` implements the DRM GPU virtual address manager. It tracks a GPU VM address space, stores `struct drm_gpuva` mappings in an interval tree plus ordered list, associates mappings with backing `struct drm_gem_object` instances through `struct drm_gpuvm_bo`, and generates split/merge operation streams for VM bind style map, unmap, madvise, prefetch, and BO unmap workflows.

The file also centralizes dma-resv locking helpers for GPUVM users. It lets drivers lock the VM reservation object, external objects, objects in a VA range, or the objects touched by generated split/merge operations before page table updates are applied.

## Important APIs/Data Structures

Primary exported APIs include `drm_gpuvm_init()`, `drm_gpuvm_put()`, `drm_gpuvm_range_valid()`, `drm_gpuvm_resv_object_alloc()`, `drm_gpuvm_prepare_vm()`, `drm_gpuvm_prepare_objects()`, `drm_gpuvm_prepare_range()`, `drm_gpuvm_exec_lock()`, `drm_gpuvm_exec_lock_array()`, `drm_gpuvm_exec_lock_range()`, `drm_gpuvm_validate()`, and `drm_gpuvm_resv_add_fence()`.

GPU VA storage is built around `struct drm_gpuvm`, `struct drm_gpuva`, `struct drm_gpuvm_bo`, `struct drm_gpuva_op`, and `struct drm_gpuva_ops`. The VM owns `rb.tree`, `rb.list`, `extobj`, `evict`, `bo_defer`, a common reservation GEM object `r_obj`, range bounds, and a reserved kernel node. The file uses `INTERVAL_TREE_DEFINE()` to provide overlap queries over GPU VA ranges.

Mapping APIs include `drm_gpuva_insert()`, `drm_gpuva_remove()`, `drm_gpuva_link()`, `drm_gpuva_unlink()`, `drm_gpuva_unlink_defer()`, `drm_gpuva_find_first()`, `drm_gpuva_find()`, `drm_gpuva_find_prev()`, `drm_gpuva_find_next()`, `drm_gpuvm_interval_empty()`, `drm_gpuva_map()`, `drm_gpuva_remap()`, and `drm_gpuva_unmap()`.

BO association APIs include `drm_gpuvm_bo_create()`, `drm_gpuvm_bo_put()`, `drm_gpuvm_bo_put_deferred()`, `drm_gpuvm_bo_deferred_cleanup()`, `drm_gpuvm_bo_find()`, `drm_gpuvm_bo_obtain_locked()`, `drm_gpuvm_bo_obtain_prealloc()`, `drm_gpuvm_bo_extobj_add()`, and `drm_gpuvm_bo_evict()`.

Operation-generation APIs include `drm_gpuvm_sm_map()`, `drm_gpuvm_sm_unmap()`, `drm_gpuvm_sm_map_exec_lock()`, `drm_gpuvm_sm_unmap_exec_lock()`, `drm_gpuvm_sm_map_ops_create()`, `drm_gpuvm_madvise_ops_create()`, `drm_gpuvm_sm_unmap_ops_create()`, `drm_gpuvm_prefetch_ops_create()`, `drm_gpuvm_bo_unmap_ops_create()`, and `drm_gpuva_ops_free()`.

## Control Flow

Initialization sets up the interval tree, ordered VA list, external-object list, evicted-object list, deferred BO cleanup list, reference count, VM bounds, common reservation object reference, and optional kernel reserved VA node. Teardown removes the kernel node, warns if active mappings or BO lists remain, drops the reservation object, and calls the driver's `vm_free` callback.

VA insertion validates address overflow, managed VM bounds, and reserved kernel overlap before inserting into the interval tree and ordered list. Removal rejects attempts to remove the reserved kernel node, deletes the tree/list entries, and drops the VM reference taken at insertion.

`drm_gpuvm_bo` creation binds one VM/object pair, takes references on both, and initializes per-GEM, per-VM, extobj, evict, and deferred-cleanup list entries. Obtain helpers preserve uniqueness by scanning the GEM GPUVA list under the required lock. Normal put removes the vm_bo from extobj, evict, and GEM lists before freeing; deferred put marks a zero-ref object as a zombie, queues it on `bo_defer`, and finishes destruction later through `drm_gpuvm_bo_deferred_cleanup()`.

Split/merge map flow validates the requested range, iterates overlapping `drm_gpuva` nodes, and emits driver callbacks or list entries for unmap, remap, and final map operations. Unmap flow iterates overlapping mappings and emits either full unmap operations or remaps for left and right fragments. Madvise reuses the map splitter but suppresses unmap generation and emits map/remap operations to split coverage boundaries.

Locking helpers wrap `drm_exec`. `drm_gpuvm_exec_lock()` locks the VM reservation object, external objects, and optional extra objects in a retry loop. Range and split/merge exec-lock helpers lock exactly the objects found in a range or touched by generated operations. Validation iterates evicted vm_bos and calls `gpuvm->ops->vm_bo_validate()`.

## Dependencies

This file depends on `drm/drm_gpuvm.h` for public structures, inline helpers, flags, and iteration macros; `drm/drm_print.h` for warnings/debug; GEM object lifetime APIs; dma-resv and `drm_exec` locking; Linux interval-tree support; linked lists, krefs, spinlocks, mutexes, and lockdep assertions.

It requires driver-provided `struct drm_gpuvm_ops` callbacks for VM free, optional vm_bo/op allocation and freeing, split/merge callbacks, and evicted BO validation. Some behavior changes when `DRM_GPUVM_RESV_PROTECTED` or immediate-mode flags are set.

## Integration Points

GPU drivers embed or allocate `struct drm_gpuvm`, `struct drm_gpuva`, and optionally custom `struct drm_gpuvm_bo`/operation objects, then call the exported helpers from their VM bind, page table update, eviction, and validation paths.

The common reservation object integrates VM-private GEM objects into dma-resv locking. External and evicted lists integrate with BO eviction recovery and submit-time validation. The exported split/merge APIs integrate with UAPI VM bind implementations that must calculate page table deltas before updating hardware page tables and the DRM GPUVM model.

## Risks

The main risks are locking-contract violations. GEM GPUVA lists must be protected by the GEM dma-resv lock or `gpuva.lock`; VM extobj and evict list iteration must not be concurrently reused without an outer lock; and resv-protected mode requires the VM common dma-resv lock where asserted.

Reference lifetime is subtle around `drm_gpuvm_bo_put()`, deferred cleanup, zombie list entries, and GEM object destruction. Calling normal put while holding a GEM GPUVA mutex can free the object containing that mutex; immediate-mode users are directed toward deferred cleanup.

Address arithmetic is overflow-sensitive and range validity must exclude the kernel reserved node. Split/merge operations are only valid against the current VM model; callers that create an op list must either process or abandon it and update the VM view before generating another dependent list.

## Test/Build Signals

The file exports many GPL symbols and declares `MODULE_DESCRIPTION("DRM GPUVM")` with GPL licensing, so `CONFIG_DRM_GPUVM` style build coverage should catch unresolved dependencies and export mismatches. Useful runtime signals include DRM warnings about non-empty VA trees, extobj/evict/deferred lists at VM teardown, lockdep assertions for GEM GPUVA and reservation locks, and error returns from invalid ranges or missing operation callbacks.

Behavioral tests should cover overlapping map/unmap cases, reserved-range rejection, duplicate VM/object BO obtain behavior, deferred cleanup, evicted-object validation, and `drm_exec` retry paths.
