# Research: sources/linux/drivers/gpu/drm/nouveau/nvkm/subdev/fault/Kbuild

## Purpose
This build file lists the nouveau fault subdevice objects included in `nvkm-y`.

## Important APIs/Data Structures
It has no C APIs or data structures. Its object list includes `base.o`, `user.o`, `gp100.o`, `gv100.o`, `tu102.o`, and `gp10b.o`.

## Control Flow
There is no runtime flow. Kbuild uses these object entries to compile and link the fault subsystem.

## Dependencies
Depends on the kernel Kbuild system and the corresponding source files existing in the fault directory.

## Integration Points
This file integrates base, user-facing, and generation-specific fault handlers into the NVKM build.

## Risks
The listed `user.o` and `tu102.o` are outside the requested research files but still part of the build. Changing this list can create missing constructors or unused code.

## Test/Build Signals
The primary signal is successful nouveau/NVKM build and link with fault subdevice support.
