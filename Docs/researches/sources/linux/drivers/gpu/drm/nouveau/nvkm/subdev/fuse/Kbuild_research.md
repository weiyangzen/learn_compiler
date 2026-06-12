# Research: sources/linux/drivers/gpu/drm/nouveau/nvkm/subdev/fuse/Kbuild

## Purpose
This Kbuild fragment lists the fuse subdevice objects built into NVKM.

## Important APIs/Data Structures
It appends `base.o`, `nv50.o`, `gf100.o`, and `gm107.o` to `nvkm-y`.

## Control Flow
There is no runtime control flow. The build system consumes the object list.

## Dependencies
It depends on the parent Nouveau Kbuild including the fuse fragment.

## Integration Points
It links the common fuse framework and chip-specific read implementations into the driver.

## Risks
Omitting a fuse object breaks constructor availability for affected chips. Adding stale entries causes build failures.

## Test/Build Signals
Successful kernel build with these object files is the relevant signal.
