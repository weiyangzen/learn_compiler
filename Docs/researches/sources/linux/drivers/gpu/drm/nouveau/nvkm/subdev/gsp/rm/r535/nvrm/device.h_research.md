# Research: sources/linux/drivers/gpu/drm/nouveau/nvkm/subdev/gsp/rm/r535/nvrm/device.h

## Purpose
Defines r535 RM device and subdevice allocation classes and payloads.

## Important APIs/data structures
`NV01_DEVICE_0` uses `NV0080_ALLOC_PARAMETERS`, carrying device ID, sharing/target handles, VA sizing/range fields, flags, and VA mode. `NV20_SUBDEVICE_0` uses `NV2080_ALLOC_PARAMETERS` with `subDeviceId`.

## Control flow
No executable logic is present. Device constructors allocate an RM device beneath a client, then allocate a subdevice beneath that device.

## Dependencies
Depends on `nvrm/nvtypes.h`. VMM, display, FIFO, GR, FBSR, and GSP internal-control paths all rely on valid device/subdevice RM handles.

## Integration points
`gsp.c` populates `gsp->internal.device.object` and `.subdevice` from static-info handles. `vmm.c` constructs per-VMM client/device pairs via `nvkm_gsp_client_device_ctor()`.

## Risks
Incorrect VA mode or internal VA range fields can break VASpace construction. Subdevice ID must match RM expectations, especially in multi-GPU or partitioned scenarios.

## Test/build signals
Build validation comes from client/device constructor users. Runtime confidence comes from successful device/subdevice controls such as display static-info, FIFO tables, and VASpace DMA page-directory commands.
