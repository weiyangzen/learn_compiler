# Research: sources/linux/drivers/gpu/drm/nouveau/nvkm/subdev/gpio/Kbuild

## Purpose
This Kbuild fragment lists GPIO subdevice objects included in NVKM.

## Important APIs/Data Structures
It appends `base.o`, `nv10.o`, `nv50.o`, `g94.o`, `gf119.o`, `gk104.o`, and `ga102.o` to `nvkm-y`.

## Control Flow
There is no runtime flow. The build system compiles the common GPIO layer and all listed generation-specific implementations.

## Dependencies
It depends on the parent Nouveau Kbuild including this fragment.

## Integration Points
It makes GPIO constructors and helper variants available to the broader NVKM device initialization tables.

## Risks
Missing objects remove support for a hardware generation. Extra stale objects cause build errors.

## Test/Build Signals
Successful Nouveau/NVKM build with all listed GPIO objects linked is the key signal.
