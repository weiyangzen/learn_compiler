# Research: sources/linux/drivers/gpu/drm/nouveau/nvkm/subdev/mmu/ummu.h

## Purpose
Declares the private user MMU root object and constructor.

## Important APIs/Data Structures
`struct nvkm_ummu` embeds `struct nvkm_object` and stores `struct nvkm_mmu *mmu`. It declares `nvkm_ummu_new()`.

## Control Flow
No executable flow; implementation in `ummu.c` uses this structure to service methods and enumerate child classes.

## Dependencies
Depends on `core/object.h` and MMU `priv.h`.

## Integration Points
Provides the type contract between MMU base construction and user-facing memory/VMM child object implementations.

## Risks
Any layout/signature mismatch would break `nvkm_ummu()` container use in `umem.c` and `uvmm.c`.

## Test/Build Signals
Build signal is compile-time agreement across `base.c`, `ummu.c`, `umem.c`, and `uvmm.c`.
