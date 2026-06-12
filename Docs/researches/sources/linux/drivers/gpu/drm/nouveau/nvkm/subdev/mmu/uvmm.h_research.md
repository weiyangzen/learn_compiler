# Research: sources/linux/drivers/gpu/drm/nouveau/nvkm/subdev/mmu/uvmm.h

## Purpose
Declares the private user VMM object wrapper and constructor.

## Important APIs/Data Structures
`struct nvkm_uvmm` embeds `struct nvkm_object` and stores a referenced `struct nvkm_vmm *`. It declares `nvkm_uvmm_new()` and a `nvkm_uvmm()` container macro.

## Control Flow
No executable flow; `uvmm.c` implements construction, destruction, lookup, and methods using this structure.

## Dependencies
Depends on `core/object.h` and `vmm.h`.

## Integration Points
Connects the MMU user root's VMM child class to the internal VMM implementation.

## Risks
Lifetime is reference-count sensitive: the implementation must unref `vmm` exactly once for each successful construction/reference.

## Test/Build Signals
Build signal is compile-time agreement with `uvmm.c` and `ummu.c`.
