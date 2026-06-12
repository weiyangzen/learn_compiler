# Research: sources/linux/drivers/gpu/drm/nouveau/nvkm/engine/bsp/Kbuild

## Purpose
Build fragment for the NVKM BSP video bitstream processor engine implementation.

## Important APIs/data structures
Appends `nvkm/engine/bsp/g84.o` to `nvkm-y`.

## Control flow
Included from `nvkm/engine/Kbuild`, causing the G84 BSP implementation to be compiled into Nouveau.

## Dependencies
Depends on `g84.c` and the shared Xtensa/BSP engine support it calls.

## Integration points
Connects G84 BSP engine creation to the driver build.

## Risks
This fragment only lists one implementation; missing newer/older BSP variants would be a build integration issue in adjacent fragments, not local logic.

## Test/build signals
Kernel build/link confirms the BSP object is present. Runtime engine probe should resolve `g84_bsp_new()` where selected by device tables.
