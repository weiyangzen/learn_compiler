# Research: sources/linux/drivers/gpu/drm/nouveau/nouveau_mem.h

## Purpose
`nouveau_mem.h` declares Nouveau's TTM resource wrapper around NVIF memory and VMAs.

## Important APIs/Data Structures
`struct nouveau_mem` embeds `struct ttm_resource`, stores the owning `nouveau_drm`, two NVIF VMAs, NVIF memory object, and kind/compression metadata. `nouveau_mem()` converts a TTM resource to this wrapper. The API allocates/deletes resources, creates VRAM or host NVIF memory, maps/finalizes memory, and checks placement intersection/compatibility.

## Control Flow
Consumers allocate a `nouveau_mem`, initialize the embedded TTM resource, construct backing NVIF memory with either `nouveau_mem_vram()` or `nouveau_mem_host()`, map it with `nouveau_mem_map()` when needed, and tear down with `nouveau_mem_fini()`/`nouveau_mem_del()`.

## Dependencies
The header depends on TTM resource types, TTM TT, NVIF VMM/VMA/memory objects, and Nouveau DRM state.

## Integration Points
TTM resource managers in `nouveau_ttm.c`, SGDMA binding, and VMM mapping paths all use this abstraction to connect TTM placements to NVIF memory handles.

## Risks
`nouveau_mem()` assumes the passed resource is Nouveau-owned. Kind/compression metadata must match MMU type capabilities, or mappings can be invalid or downgraded by the implementation.

## Test/Build Signals
Build signals are successful TTM manager linkage. Runtime signals include VRAM/GART BO allocation, eviction intersection checks, and correct NVIF memory destruction without leaked VMAs.
