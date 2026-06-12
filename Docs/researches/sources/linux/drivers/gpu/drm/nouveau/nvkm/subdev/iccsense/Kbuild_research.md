# Research: sources/linux/drivers/gpu/drm/nouveau/nvkm/subdev/iccsense/Kbuild

## Purpose
Adds the ICC sense subdev core and GF100 implementation objects to the Nouveau nvkm build.

## Important APIs/Data Structures
Uses `nvkm-y += nvkm/subdev/iccsense/base.o` and `nvkm-y += nvkm/subdev/iccsense/gf100.o`.

## Control Flow
There is no runtime flow. Kbuild includes these objects when building the Nouveau nvkm component.

## Dependencies
Depends on the parent Kbuild and both listed C files compiling under the same configuration.

## Integration Points
Build graph entry for the current-sense/power-budget support files in this subset.

## Risks
If the build list omits `base.o`, the GF100 constructor cannot rely on common helpers. If it omits `gf100.o`, device tables lose the generation entry point.

## Test/Build Signals
A successful Nouveau build and absence of unresolved ICC sense symbols are the primary signals.
