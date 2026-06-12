# Research: sources/linux/drivers/gpu/drm/nouveau/nvkm/core/gpuobj.c

## Purpose
Implements GPU object allocation, suballocation, mapping, read/write accessors, and memory-copy helpers for NVKM.

## Important APIs/data structures
Exports `nvkm_gpuobj_new()`, `nvkm_gpuobj_del()`, `nvkm_gpuobj_wrap()`, `nvkm_gpuobj_memcpy_to()`, and `nvkm_gpuobj_memcpy_from()`. Uses `struct nvkm_gpuobj`, parent/child heap allocator `nvkm_mm`, `nvkm_memory`, and fast/slow `nvkm_gpuobj_func` access tables.

## Control flow
Objects are either suballocated from a parent GPU object heap or backed by new INST memory. Acquire switches to fast mapped access when `nvkm_kmap()` succeeds, otherwise slow memory accessors are used. Creation can zero the allocation. Deletion frees parent heap nodes, finalizes local heap, unrefs memory, and frees.

## Dependencies
Depends on instance memory, BAR/MMU mapping, NVKM memory accessors, and the core allocator in `mm.c`.

## Integration points
Used by RAMHT, channel context binding, engine object storage, and other GPU-visible control structures.

## Risks
Alignment sign controls head/tail allocation, which is easy to misuse. Parent heap fragmentation can fail suballocations. Fast accessor state must be released correctly after mapping.

## Test/build signals
Tests should allocate parent and child objects with varying alignment, zeroing, map/read/write access, and deletion under fragmentation. Build checks memory and MM APIs.
