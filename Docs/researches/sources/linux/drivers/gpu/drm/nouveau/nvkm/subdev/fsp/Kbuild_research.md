# Research: sources/linux/drivers/gpu/drm/nouveau/nvkm/subdev/fsp/Kbuild

## Purpose
This Kbuild fragment selects the FSP subdevice objects that become part of `nvkm-y`.

## Important APIs/Data Structures
It appends `base.o`, `gh100.o`, `gb100.o`, and `gb202.o` to the Nouveau NVKM object list.

## Control Flow
There is no runtime control flow. The kernel build system includes this fragment and compiles the listed FSP implementations into the driver.

## Dependencies
It depends on the surrounding Nouveau Kbuild hierarchy invoking the subdirectory fragment.

## Integration Points
It integrates the common FSP implementation and GH100/GB100/GB202 chip-family variants with the NVKM build.

## Risks
Missing an object here makes the corresponding constructor unavailable even if source exists. Adding a file here without matching declarations or source support causes build failures.

## Test/Build Signals
The primary signal is successful kernel module compilation with the expected FSP objects linked.
