# Research: sources/linux/drivers/gpu/drm/nouveau/nvkm/engine/msppp/Kbuild

## Purpose
Lists MSPPP engine objects included in the NVKM build.

## Important APIs/Data Structures
Uses `nvkm-y +=` for `base.o`, `g98.o`, `gt215.o`, and `gf100.o`.

## Control Flow
No runtime flow exists. Kbuild includes these objects during nouveau compilation.

## Dependencies
Depends on Kbuild and the listed MSPPP source files.

## Integration Points
Ensures the shared constructor and generation-specific MSPPP constructors are linked.

## Risks
Missing base or generation objects would remove MSPPP hardware support or cause unresolved symbols.

## Test/Build Signals
Build signal is successful compilation and linkage of all listed objects.
