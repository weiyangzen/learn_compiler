# Research: sources/linux/drivers/gpu/drm/nouveau/nouveau_bo74c1.c

## Purpose
Provides an `NV74C1` execution path used as a BO move helper on hardware where the CRYPT engine can perform copies.

## Important APIs/Data Structures
Exports `nv84_bo_move_exec`. It uses `struct nouveau_mem` VMA slots, `struct nvif_push`, TTM resources, and raw `PUSH_NVSQ` method writes for class `NV74C1`.

## Control Flow
The function waits for push space, then emits the transfer size, source upper/lower address, destination upper/lower address, and a mode word indicating copy mode without a query. It returns synchronously after command emission; fencing is handled by the caller in `nouveau_bo_move_m2mf`.

## Dependencies
Depends on Nouveau BO/DMA/memory headers and `nvif/push206e.h`.

## Integration Points
`nouveau_bo_move_init` selects this implementation for class `0x74c1` under the `CRYPT` method entry. It is an alternative accelerated move backend used before later DMA copy classes.

## Risks
The method values are raw offsets rather than named class fields in this file, making drift against hardware definitions harder to spot. It assumes `nouveau_bo_move_prep` placed source and destination addresses in `mem->vma[0]` and `[1]`.

## Test/Build Signals
Build coverage validates push macro availability. Runtime signal is `MM: using CRYPT for buffer copies` on matching hardware and successful TTM migrations without falling back to software copies.
