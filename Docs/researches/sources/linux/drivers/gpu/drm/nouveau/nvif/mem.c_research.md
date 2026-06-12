# Research: sources/linux/drivers/gpu/drm/nouveau/nvif/mem.c

## Purpose
Implements client-side NVIF memory object allocation, type selection, optional mapping, and destruction.

## Important APIs/data structures
Exports `nvif_mem_ctor()`, `nvif_mem_ctor_type()`, `nvif_mem_ctor_map()`, and `nvif_mem_dtor()`. Uses `struct nvif_mem`, `struct nvif_mmu`, MMU memory type table, and `struct nvif_mem_v0`.

## Control flow
`nvif_mem_ctor()` scans MMU memory types for one matching requested flags and calls `nvif_mem_ctor_type()`. Type construction builds a memory object request, copies optional arguments, creates the object, and records type/page/address/size from returned args. `ctor_map()` additionally maps the object and unwinds on map failure.

## Dependencies
Depends on NVIF MMU discovery, memory interface `if000a`, NVIF object creation/mapping, and client memory class selected by `nvif_mmu_ctor()`.

## Integration points
Used by VMM mappings, channel push/semaphore memory, firmware upload buffers, and other GPU-visible allocations.

## Risks
Type matching is first-fit and may select an unexpected heap if flags are too broad. Stack-vs-heap argument allocation must preserve copied return data before freeing.

## Test/build signals
Tests should allocate VRAM, host, mappable, and coherent memory combinations, map/unmap objects, and verify returned page/size fields.
