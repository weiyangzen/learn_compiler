# Research: sources/linux/drivers/gpu/drm/nouveau/nvkm/engine/nvdec/Kbuild

## Purpose
Lists NVDEC engine objects included in the NVKM build.

## Important APIs/Data Structures
Uses `nvkm-y +=` for `base.o`, `gm107.o`, `tu102.o`, and `ga102.o`.

## Control Flow
No runtime flow exists. Kbuild links the NVDEC base and generation files.

## Dependencies
Depends on kernel Kbuild and listed NVDEC sources.

## Integration Points
Makes base construction and GM107/TU102/GA102 constructors available to device setup.

## Risks
Missing `base.o` breaks all wrappers; missing generation objects removes hardware support.

## Test/Build Signals
Build signal is successful compilation and linkage of all listed NVDEC objects.
