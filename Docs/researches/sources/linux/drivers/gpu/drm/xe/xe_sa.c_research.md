# Research: sources/linux/drivers/gpu/drm/xe/xe_sa.c

## Purpose
Implements Xe suballocated BO manager helpers for small GPU-visible allocations backed by a pinned BO, with optional shadow BO support and CPU staging for iomem mappings.

## Important APIs/Data Structures
- `__xe_sa_bo_manager_init()` creates the backing BO, optional shadow BO, CPU pointer, and DRM suballocator manager.
- `__xe_sa_bo_new()`, `xe_sa_bo_alloc()`, `xe_sa_bo_init()`, and `xe_sa_bo_free()` allocate and free suballocations.
- `xe_sa_bo_flush_write()` and `xe_sa_bo_sync_read()` synchronize iomem-backed suballocations.
- `xe_sa_bo_swap_shadow()` and `xe_sa_bo_sync_shadow()` manage shadow BO swapping/syncing.

## Control Flow
Manager init allocates a managed pinned GGTT BO, sets `cpu_ptr` either directly to the vmap or to a kernel buffer for iomem, optionally allocates a shadow BO under a swap mutex, initializes the DRM suballocator, and registers managed cleanup. Suballocations are made from the managed range excluding the guard. Flush/read paths copy between CPU staging memory and BO mappings only when the BO is iomem.

## Dependencies
Depends on DRM managed allocation, DRM suballocation helpers, Xe BO creation/pinning/mapping, Xe device/tile types, and Xe map copy helpers.

## Integration Points
Used by components that need many small GGTT/GPU-visible chunks, such as batch/state allocation managers.

## Risks
Shadow operations require the caller to hold `swap_guard`. Oversized suballocations return `-ENOBUFS`. Iomem-backed buffers require explicit flush/sync or GPU/CPU data can become stale.

## Test/Build Signals
Build coverage checks DRM suballoc and Xe BO integration. Runtime validation should allocate/free suballocations, test iomem flush/sync, and exercise shadow swap when configured.
