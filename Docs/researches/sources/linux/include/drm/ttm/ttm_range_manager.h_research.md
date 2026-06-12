# Research: sources/linux/include/drm/ttm/ttm_range_manager.h

## Purpose
Declares the standard TTM range resource manager backed by DRM memory-manager nodes.

## Important APIs/Data Structures
`struct ttm_range_mgr_node` extends `struct ttm_resource` with a flexible array of `drm_mm_node` allocations. `to_ttm_range_mgr_node()` upcasts a resource. `ttm_range_man_init/fini` wrap nocheck functions with compile-time bounds checks against `TTM_NUM_MEM_TYPES`.

## Control Flow
A TTM device initializes a range manager for a memory type, allocations produce range-manager resources containing one or more DRM MM nodes, and teardown finalizes the manager when no resources remain.

## Dependencies
Depends on TTM resource/device headers and `drm_mm`.

## Integration Points
Integrates generic TTM resource management with the DRM range allocator for VRAM, aperture, or other linear address spaces.

## Risks
Memory type indexes must be below `TTM_NUM_MEM_TYPES`; the wrappers catch constant out-of-range values but dynamic values still need caller discipline. Resource upcasts require the resource to actually be range-manager backed.

## Test/Build Signals
Build signals include compile-time bounds failures for constant bad types. Runtime signals include successful range allocation/free and clean manager finalization.
