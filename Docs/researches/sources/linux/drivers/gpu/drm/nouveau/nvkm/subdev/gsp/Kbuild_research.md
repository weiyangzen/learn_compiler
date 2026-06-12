# Research: sources/linux/drivers/gpu/drm/nouveau/nvkm/subdev/gsp/Kbuild

## Purpose
This Kbuild fragment selects the GSP subdevice implementation files and includes the RM subdirectory build rules.

## Important APIs/Data Structures
It appends common `base.o` and `fwsec.o`, chip-family files from GV100 through GB202, and includes `nvkm/subdev/gsp/rm/Kbuild`.

## Control Flow
There is no runtime flow. The kernel build system compiles the listed GSP and RM objects into NVKM.

## Dependencies
It depends on parent Nouveau Kbuild integration and on the listed source files being present.

## Integration Points
It connects GSP firmware boot, firmware security, chip variants, and RM API implementations into a single build path.

## Risks
Missing objects break chip-family constructors or common GSP functions. Including RM Kbuild is necessary for GSP-RM backends referenced by chip firmware-interface tables.

## Test/Build Signals
Successful module build with all GSP and RM symbols linked is the primary signal.
