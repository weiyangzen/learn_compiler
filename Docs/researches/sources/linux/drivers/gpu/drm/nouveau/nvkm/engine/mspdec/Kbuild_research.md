# Research: sources/linux/drivers/gpu/drm/nouveau/nvkm/engine/mspdec/Kbuild

## Purpose
Lists MSPDEC engine objects included in the NVKM build.

## Important APIs/Data Structures
Uses `nvkm-y +=` for `base.o`, `g98.o`, `gt215.o`, `gf100.o`, and `gk104.o`.

## Control Flow
No runtime flow exists. Kbuild compiles and links these MSPDEC generation files into nouveau.

## Dependencies
Depends on the kernel Kbuild system and the source files listed in this directory.

## Integration Points
Ensures base Falcon construction and each generation-specific MSPDEC constructor are available to device tables.

## Risks
Omitting `base.o` breaks all wrappers; omitting a generation object removes support for that class.

## Test/Build Signals
Build signal is successful compilation and linking of all listed MSPDEC objects.
