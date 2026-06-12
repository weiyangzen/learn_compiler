# Research: sources/linux/drivers/gpu/drm/nouveau/nvkm/core/mm.c

## Purpose
Implements a simple range allocator used for GPU object heaps and other NVKM-managed address spaces.

## Important APIs/data structures
Exports `nvkm_mm_init()`, `nvkm_mm_fini()`, `nvkm_mm_head()`, `nvkm_mm_tail()`, `nvkm_mm_free()`, and `nvkm_mm_dump()`. Uses `struct nvkm_mm`, `struct nvkm_mm_node`, node list, free list, heap/type tags, block size, and hole markers.

## Control flow
Initialization appends heap ranges, inserting hole nodes for gaps. Head/tail allocation scans the free list forward or backward, applies heap/type/align/block constraints, splits nodes at head or tail, marks allocated type, and removes from free list. Free merges adjacent free nodes and reinserts into free list in offset order. Fini verifies only heap nodes remain free before deleting lists.

## Dependencies
Depends on kernel list APIs, allocation helpers, alignment macros, and NVKM MM type constants.

## Integration points
Used by GPU object suballocation and likely other memory/resource managers.

## Risks
Allocator has no internal locking; callers must serialize. Alignment must be nonzero and sensible. Fini returns `-EBUSY` if allocations remain, which can expose leaks during teardown.

## Test/build signals
Test head/tail allocation, free coalescing, holes, heap filtering, alignment boundaries, fragmentation, and busy fini detection.
