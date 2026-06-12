# Research: sources/linux/drivers/gpu/drm/nouveau/nvkm/subdev/gsp/rm/r535/client.c

## Purpose
`client.c` implements the R535-specific root client allocation callback.

## Important APIs/Data Structures
`r535_gsp_client_ctor` allocates an `NV01_ROOT` object using `NV0000_ALLOC_PARAMETERS`, sets the client handle and process ID, and writes the allocation. `r535_client` exposes this as `nvkm_rm_api_client`.

## Control Flow
The constructor obtains an allocation payload for the client object itself, fills root-client parameters, and submits the allocation RPC.

## Dependencies
It depends on `<rm/rm.h>`, generated `nvrm/client.h`, and common RM allocation helpers.

## Integration Points
The generic `nvkm_gsp_client_ctor` calls this callback after reserving an IDR client ID.

## Risks
A bad root handle or process ID setup prevents all child RM allocations. The function assumes the common client object has already been initialized with handles.

## Test/Build Signals
Runtime signal is successful root client creation before device/subdevice/display/engine allocations begin.
