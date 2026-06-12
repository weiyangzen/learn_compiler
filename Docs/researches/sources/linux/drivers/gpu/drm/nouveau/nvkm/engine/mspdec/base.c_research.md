# Research: sources/linux/drivers/gpu/drm/nouveau/nvkm/engine/mspdec/base.c

## Purpose
Provides the shared MSPDEC Falcon-engine constructor.

## Important APIs/Data Structures
`nvkm_mspdec_new_()` accepts a `struct nvkm_falcon_func`, device, subdevice type, instance, and output engine pointer.

## Control Flow
The helper delegates directly to `nvkm_falcon_new_()` with enable set to true and Falcon base address `0x085000`.

## Dependencies
Includes `priv.h` and depends on the generic NVKM Falcon constructor.

## Integration Points
All MSPDEC generation files call this helper with their generation-specific Falcon function table.

## Risks
The hard-coded base address must match MSPDEC hardware. Changing enable behavior or address would affect every MSPDEC generation.

## Test/Build Signals
Build signal is linkage from G98/GT215/GF100/GK104 wrappers. Runtime signal is Falcon construction at `0x085000`.
