# Research: sources/linux/drivers/gpu/drm/nouveau/nvkm/engine/nvenc/Kbuild

## Purpose
Lists NVENC engine objects included in the NVKM build.

## Important APIs/Data Structures
Uses `nvkm-y +=` for `base.o`, `gm107.o`, and `tu102.o`.

## Control Flow
No runtime control flow exists. Kbuild links these NVENC objects into the driver.

## Dependencies
Depends on the kernel Kbuild system and listed NVENC source files.

## Integration Points
Ensures shared NVENC base code and generation wrappers are available.

## Risks
Missing base or generation objects would remove constructor availability.

## Test/Build Signals
Build signal is successful compilation and linkage of all listed NVENC objects.
