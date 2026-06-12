# Research: sources/linux/drivers/gpu/drm/nouveau/nouveau_bo9039.c

## Purpose
Implements Fermi `NV9039` M2MF BO migration using virtual source/destination addresses and the `LAUNCH_DMA` method.

## Important APIs/Data Structures
Exports `nvc0_bo_move_m2mf` and `nvc0_bo_move_init`. Uses `struct nouveau_mem`, TTM resources, `struct nvif_push`, and `cl9039.h` method fields.

## Control Flow
Move setup fetches source and destination temporary VMA addresses from `old_reg`'s memory wrapper, computes page count, and loops in chunks capped at 2047 pages. Each iteration programs destination and source offsets, page pitch and line count, then launches a pitch-to-pitch DMA with no interrupt and one-word semaphore structure. Init writes `SET_OBJECT`.

## Dependencies
Depends on Nouveau BO/DMA/memory headers, `nvif/push906f.h`, and `NV9039` class definitions.

## Integration Points
Selected in `nouveau_bo_move_init` for class `0x9039` if newer copy engines are unavailable. It shares initialization naming with Fermi-era `nvc0_bo_move_init` used by several copy-class entries.

## Risks
The copy disables completion flush in `LAUNCH_DMA`, so correctness relies on the surrounding fence creation/wait/cleanup in `nouveau_bo.c`. Address and page-count programming must fit class limits.

## Test/Build Signals
Expected runtime log is `MM: using M2MF for buffer copies` on Fermi-class hardware. Migration tests should stress VRAM-to-GART and GART-to-VRAM copies and verify no fence timeout fallback to memcpy.
