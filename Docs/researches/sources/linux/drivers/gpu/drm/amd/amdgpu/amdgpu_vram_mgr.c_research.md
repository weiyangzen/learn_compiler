# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/amdgpu_vram_mgr.c

## Purpose
`amdgpu_vram_mgr.c` implements AMDGPU's TTM VRAM resource manager using `gpu_buddy`. It allocates and frees VRAM blocks for BOs, tracks visible VRAM usage, handles reserved VRAM ranges, exports VRAM allocations as scatter-gather tables, exposes memory sysfs attributes, and provides debug/placement callbacks to TTM.

## Important APIs/Data Structures
- `struct amdgpu_vram_reservation` tracks pending and committed reserved VRAM ranges.
- TTM callbacks in `amdgpu_vram_mgr_func` are `amdgpu_vram_mgr_new`, `amdgpu_vram_mgr_del`, `amdgpu_vram_mgr_intersects`, `amdgpu_vram_mgr_compatible`, and `amdgpu_vram_mgr_debug`.
- Public helpers include `amdgpu_vram_mgr_reserve_range`, `amdgpu_vram_mgr_query_page_status`, `amdgpu_vram_mgr_query_address_block_info`, `amdgpu_vram_mgr_bo_visible_size`, `amdgpu_vram_mgr_alloc_sgt`, `amdgpu_vram_mgr_free_sgt`, `amdgpu_vram_mgr_vis_usage`, `amdgpu_vram_mgr_clear_reset_blocks`, `amdgpu_vram_mgr_init`, and `amdgpu_vram_mgr_fini`.
- Sysfs attributes expose total VRAM, visible VRAM, used VRAM, used visible VRAM, and vendor.

## Control Flow
Initialization registers a DRM memory cgroup region, initializes the TTM resource manager and buddy allocator, sets manager callbacks, publishes the manager for `TTM_PL_VRAM`, and marks it used. Allocation computes placement bounds, max usable bytes, contiguity and page-size constraints, optional GFX12 DCC alignment expansion, and buddy flags. It then allocates one or more buddy blocks under `mgr->lock`, records the current task, optionally trims DCC padding, computes resource start/contiguity/visible usage, sets bus caching, and returns the TTM resource.

Free removes the allocation from the task query list, computes visible usage, frees buddy blocks, tries to satisfy pending reservations, subtracts visible usage, and releases the TTM resource. Reservation APIs queue fixed ranges, try to allocate them from the buddy allocator, and move successful reservations to `reserved_pages`.

SGT export iterates the resource cursor, splits segments to at most `AMDGPU_MAX_SG_SEGMENT_SIZE`, maps physical VRAM aperture addresses with `dma_map_resource`, and fills an sg table; free unmaps and releases it. Finalization disables the manager, evicts all resources, frees reservations, destroys the buddy allocator except for app APU, and unregisters the TTM manager.

## Dependencies
The file depends on TTM resource management, DRM memory cgroups, DRM/gpu buddy allocation, DMA mapping APIs, AMDGPU BO/GMC/resource cursor helpers, and ATOM VRAM vendor constants.

## Integration Points
It backs AMDGPU VRAM BO placement, visible VRAM accounting used by sysfs and display/import paths, fixed VRAM reservations, dma-buf peer access via SGT export, placement compatibility checks for TTM eviction, and debug dumps. `amdgpu_vm.c` relies on VRAM reservation constants and page-table allocation pressure controlled here.

## Risks
Buddy block allocation flags must match BO requirements; fallback from contiguous to noncontiguous allocation is conditional and easy to regress. Visible usage accounting must stay balanced across allocation, reservation, and free paths. GFX12 DCC alignment expands and trims allocations, which risks resource size/start mismatches. `query_address_block_info` is linear over allocated resources and blocks under the manager mutex. Finalization returns early if eviction fails, leaving cleanup incomplete.

## Test/Build Signals
Signals include successful `gpu_buddy_init`, VRAM BO allocations with contiguous, cleared, topdown, ranged, and DCC flags, accurate sysfs memory values, balanced `vis_usage`, successful reservation status queries, SGT export/import DMA mapping, TTM debug output, and clean manager fini after evicting all VRAM resources.
