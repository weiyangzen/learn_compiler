# Research: sources/linux/drivers/gpu/drm/nouveau/nvkm/subdev/gsp/rm/tu1xx.c

## Purpose
Defines the TU1xx GPU-side RM capability descriptor used by GSP-backed Turing devices.

## Important APIs/Data Structures
Exports `const struct nvkm_rm_gpu tu1xx_gpu`, which maps GPU class/capability information to the RM framework and references FIFO/engine class constants for Turing.

## Control Flow
There is no active flow. The descriptor is selected from a GSP function table and later read by RM engine/channel allocation code when choosing class IDs or GPU-specific behavior.

## Dependencies
Includes `gpu.h`, FIFO private declarations, and `nvif/class.h` for class constants.

## Integration Points
Wired into TU102/TU116 GSP function tables through `.rm.gpu = &tu1xx_gpu` so both R535 and R570 RM implementations can share Turing GPU class knowledge.

## Risks
A wrong class mapping can make channel or engine allocation use an unsupported RM class. Since this is a constant table, failures appear later during object allocation.

## Test/Build Signals
Linking users of `tu1xx_gpu` validates symbol availability. Runtime signs are successful channel/engine object creation on TU10x/TU11x devices.
