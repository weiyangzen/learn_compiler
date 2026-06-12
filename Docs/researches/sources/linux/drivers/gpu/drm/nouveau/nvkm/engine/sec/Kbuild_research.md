# Research: sources/linux/drivers/gpu/drm/nouveau/nvkm/engine/sec/Kbuild

## Purpose
Lists SEC engine objects included in the NVKM build.

## Important APIs/Data Structures
Uses `nvkm-y += nvkm/engine/sec/g98.o`.

## Control Flow
No runtime control flow exists. Kbuild links the G98 SEC object into nouveau.

## Dependencies
Depends on kernel Kbuild and the referenced SEC source file outside this work item.

## Integration Points
Controls inclusion of the G98 SEC engine implementation in the NVKM build.

## Risks
This work item includes only the Kbuild file, so behavior of `g98.o` is not described here. Removing the assignment would remove SEC support from this build path.

## Test/Build Signals
Build signal is successful compilation and linkage of `nvkm/engine/sec/g98.o`.
