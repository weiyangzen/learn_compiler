# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/amdgpu_gtt_mgr.c

## Purpose
`amdgpu_gtt_mgr.c` implements the TTM resource manager for AMDGPU GTT/GART address-space allocations. It tracks GPU-visible GART ranges with `drm_mm`, exposes sysfs usage totals, supports deferred address assignment for resources without fixed placement, allocates raw GART entries for mappings not tied to BOs, and recovers GART mappings after reset.

## Important APIs/Data Structures
- `amdgpu_gtt_mgr_attr_group` exposes `mem_info_gtt_total` and `mem_info_gtt_used`.
- `amdgpu_gtt_mgr_has_gart_addr` checks whether a TTM range node has an allocated `drm_mm_node`.
- `amdgpu_gtt_mgr_alloc_entries` and `amdgpu_gtt_mgr_free_entries` allocate/free standalone GART entries using a reserved color.
- `amdgpu_gtt_mgr_recover` iterates allocated BO-backed nodes and calls `amdgpu_ttm_recover_gart`.
- `amdgpu_gtt_mgr_init` and `amdgpu_gtt_mgr_fini` attach/detach the TTM manager for `TTM_PL_TT`.
- Internal `amdgpu_gtt_mgr_new`, `amdgpu_gtt_mgr_del`, `intersects`, `compatible`, and `debug` implement `ttm_resource_manager_func`.

## Control Flow
Initialization sets `man->use_tt`, installs function callbacks, initializes the resource manager size, initializes `drm_mm` over `adev->gmc.gart_size >> PAGE_SHIFT`, and registers the manager with TTM. Allocation creates a one-node `ttm_range_mgr_node`, initializes the TTM resource, enforces manager usage for non-temporary placements, and either inserts into a requested `[fpfn, lpfn)` range or leaves the address invalid for later binding. Free removes any allocated `drm_mm_node`, finalizes the resource, and frees the node. Finalization disables the manager, evicts all resources, tears down `drm_mm`, cleans up TTM, and clears the driver manager pointer.

## Dependencies
The file depends on DRM TTM range manager APIs, `drm_mm`, sysfs attributes, AMDGPU memory manager state, and GART recovery helpers from AMDGPU TTM. It includes only `amdgpu.h` plus `drm/ttm/ttm_range_manager.h`.

## Integration Points
TTM uses this manager for `TTM_PL_TT` placements. GMC supplies total GART address-space size. Sysfs memory accounting is read from the device object. Reset/recovery paths call `amdgpu_gtt_mgr_recover` to rebind GART mappings. Raw entry allocation supports mappings such as VRAM physical or remote physical memory not associated with normal GTT BOs.

## Risks
The manager distinguishes BO-backed nodes from standalone entries by `drm_mm_node.color`; incorrect color handling can make recovery touch non-BO entries or skip BO entries. `place->lpfn` controls whether address space is allocated immediately; callers must tolerate `AMDGPU_BO_INVALID_OFFSET`. Finalization returns early if eviction fails, leaving manager state intact. Locking is spinlock-based around `drm_mm`, so callbacks must avoid sleeping inside the lock.

## Test/Build Signals
Build signals include TTM resource manager callback compatibility and sysfs attribute definitions. Runtime signals include sysfs GTT totals/used bytes, successful `drm_mm_print` debug output, absence of `-ENOSPC` for valid placements, recovery after GPU reset, and clean `ttm_resource_manager_evict_all` during device teardown.
