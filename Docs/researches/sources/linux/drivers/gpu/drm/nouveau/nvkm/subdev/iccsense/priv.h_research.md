# Research: sources/linux/drivers/gpu/drm/nouveau/nvkm/subdev/iccsense/priv.h

## Purpose
Declares private ICC sense structures for sensors, rails, and constructors used by the ICC sense subdev implementation.

## Important APIs/Data Structures
Defines `nvkm_iccsense` container macro, `struct nvkm_iccsense_sensor`, `struct nvkm_iccsense_rail`, and declarations for `nvkm_iccsense_ctor` and `nvkm_iccsense_new_`.

## Control Flow
The header has no execution. `base.c` allocates and links sensors/rails using these layouts; generation files call the declared constructors.

## Dependencies
Includes public `subdev/iccsense.h` and BIOS external-device definitions.

## Integration Points
Private ABI between generic ICC sense code and generation constructors.

## Risks
Structure layout changes affect list ownership and cleanup. Sensor references must match BIOS IDs and external-device metadata.

## Test/Build Signals
Compilation of `base.c` and `gf100.c` validates the private interface; runtime validates list management during oneinit/dtor.
