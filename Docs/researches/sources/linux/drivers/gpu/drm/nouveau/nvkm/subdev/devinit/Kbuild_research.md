# Research: sources/linux/drivers/gpu/drm/nouveau/nvkm/subdev/devinit/Kbuild

## Purpose
This build file lists the nouveau devinit subdevice objects included in `nvkm-y`.

## Important APIs/Data Structures
It does not define C APIs or structures. Its important data is the ordered set of object additions for base, NV04/NV50 families, G84/G98/GT215/MCP89, GF100/GM107/GM200/GV100/TU102/GA100, and R535 support.

## Control Flow
There is no runtime control flow. Kbuild consumes the `nvkm-y += ...` lines to include the compiled objects in the NVKM build.

## Dependencies
It depends on the kernel Kbuild system and on corresponding source files existing at the listed paths.

## Integration Points
This file integrates the devinit implementation files into the nouveau NVKM object. Adding a new devinit generation requires a matching object entry here.

## Risks
Missing an object here can leave a constructor unresolved or a chipset without devinit support. Keeping obsolete entries can break builds if source files are removed.

## Test/Build Signals
The primary signal is successful kernel module build with all listed objects compiled and linked.
