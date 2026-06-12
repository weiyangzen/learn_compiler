# Research: sources/linux/drivers/gpu/drm/nouveau/nvkm/subdev/mmu/umem.h

## Purpose
Declares the private user memory object structure and constructor used by the MMU user API.

## Important APIs/Data Structures
`struct nvkm_umem` embeds `struct nvkm_object`, records `struct nvkm_mmu *`, type flags, mappable/io booleans, referenced `struct nvkm_memory *`, client list node, and a union of BAR VMA or CPU map pointer. It declares `nvkm_umem_new()`.

## Control Flow
No executable flow; `umem.c` implements object methods and other user MMU code includes this header for type access.

## Dependencies
Depends on `core/object.h` and `mem.h`.

## Integration Points
Integrates user object infrastructure with private MMU memory allocation and mapping helpers.

## Risks
The union requires map state to distinguish IO mappings from host VA mappings accurately. Lifetime of `memory` and list membership must be maintained by implementation code.

## Test/Build Signals
Build signal is compile-time agreement between `umem.c`, `ummu.c`, and `uvmm.c` on structure layout and constructor signature.
