# Research: sources/linux/drivers/gpu/drm/nouveau/nvkm/subdev/gsp/rm/r570/client.c

## Purpose
Implements r570 RM root client construction.

## Important APIs/data structures
Exports `r570_client` as `struct nvkm_rm_api_client`. `r570_gsp_client_ctor()` fills `NV0000_ALLOC_PARAMETERS` from `nvrm/client.h`.

## Control flow
The constructor allocates an `NV01_ROOT` object using the client's own RM object as both parent/output, sets `hClient` to the assigned handle, sets `processID` to `~0`, and commits the allocation.

## Dependencies
Depends on `<rm/rm.h>`, `nvrm/client.h`, and generic GSP RM allocation helpers.

## Integration points
Used by the r570 RM API table to create RM clients before device/subdevice and per-object allocations. Event dispatch and object ownership later depend on these client handles.

## Risks
The constructor leaves `processName` zeroed and uses a sentinel process ID; this must remain acceptable to r570 firmware. Handle self-reference is required by the RM root allocation ABI.

## Test/build signals
Build signal is successful r570 client adapter compilation. Runtime signal is successful client creation before device/object allocation and clean teardown without orphaned client IDs.
