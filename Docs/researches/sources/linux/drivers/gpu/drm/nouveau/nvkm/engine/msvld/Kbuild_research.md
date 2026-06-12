# Research: sources/linux/drivers/gpu/drm/nouveau/nvkm/engine/msvld/Kbuild

## Purpose
Lists MSVLD engine objects included in the NVKM build.

## Important APIs/Data Structures
Uses `nvkm-y +=` for `base.o`, `g98.o`, `gt215.o`, `mcp89.o`, `gf100.o`, and `gk104.o`.

## Control Flow
No runtime control flow exists. Kbuild links these source files into the nouveau NVKM object set.

## Dependencies
Depends on the kernel Kbuild system and listed MSVLD source files.

## Integration Points
Ensures the MSVLD base constructor and all listed generation wrappers are available to device setup.

## Risks
Missing `base.o` breaks all wrappers; missing a generation object removes support for that hardware class.

## Test/Build Signals
Build signal is successful compilation and linkage of all listed MSVLD objects.
