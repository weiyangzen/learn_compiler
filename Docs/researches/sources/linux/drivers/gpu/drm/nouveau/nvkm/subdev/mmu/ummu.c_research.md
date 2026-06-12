# Research: sources/linux/drivers/gpu/drm/nouveau/nvkm/subdev/mmu/ummu.c

## Purpose
Implements the user-visible MMU root object, exposing heap/type/kind queries and child classes for memory and VMM objects.

## Important APIs/Data Structures
Important APIs are `nvkm_ummu_new()`, `nvkm_ummu_sclass()`, and method handlers for `NVIF_MMU_V0_HEAP`, `TYPE`, and `KIND`. `struct nvkm_ummu` wraps a `struct nvkm_mmu *`.

## Control Flow
Creation unpacks MMU args and fills DMA bits, heap count, type count, and kind count. `sclass` exposes UMEM and UVMM child classes when backend user class IDs are present. Methods validate requested indices and copy heap sizes, type flags, or kind table data back to NVIF callers.

## Dependencies
Depends on `ummu.h`, `umem.h`, `uvmm.h`, `core/client.h`, `nvif/if0008.h`, and unpack helpers.

## Integration Points
MMU base sets `mmu->user.ctor = nvkm_ummu_new`, making this the entry point for userspace MMU introspection and child object creation.

## Risks
Kind query requires caller-provided array length to match `count * sizeof(data[0])`; mismatches return `-EINVAL`. Type/heap ordering depends on MMU base construction and is part of userspace-visible behavior.

## Test/Build Signals
Build signal is common MMU constructor assigning this object. Runtime signals include correct heap/type/kind counts and child class enumeration.
