# Research: sources/linux/drivers/gpu/drm/xe/xe_ttm_vram_mgr_types.h

## Purpose
`xe_ttm_vram_mgr_types.h` defines the Xe-specific structures backing the TTM VRAM manager and its resources.

## Important APIs/Data Structures
`struct xe_ttm_vram_mgr` embeds a `struct ttm_resource_manager`, a `struct gpu_buddy`, CPU-visible size/availability counters, default page size, allocation mutex, and memory type. `struct xe_ttm_vram_mgr_resource` embeds a `struct ttm_resource`, tracks allocated buddy blocks, visible bytes used, and allocation flags.

## Control Flow
No executable flow is present. The structure layout enables container conversions from generic TTM objects to Xe manager/resource state.

## Dependencies
The header includes `<linux/gpu_buddy.h>` and `<drm/ttm/ttm_device.h>`, bringing in buddy allocator and TTM base types.

## Integration Points
The VRAM manager implementation mutates these fields during allocation, free, debug, SG export, and teardown. Stolen memory embeds `xe_ttm_vram_mgr` as a base manager to reuse the same allocation behavior.

## Risks
`visible_avail` must be protected by `lock` consistently. The `blocks` list must only contain blocks owned by the corresponding `gpu_buddy`. `mem_type` indexes into Xe placement/tile assumptions in other code, so incorrect initialization can misroute memory operations.

## Test/Build Signals
Compile-time structure availability is the main build signal. Runtime signals are stable allocation/free accounting and clean buddy teardown without leaked blocks.
