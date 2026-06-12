# Research: sources/linux/drivers/gpu/drm/nouveau/nvkm/subdev/gsp/rm/r570/nvrm/client.h

## Purpose
Defines the minimal R570 RM client allocation ABI used when Nouveau creates a root client object for firmware-managed resources.

## Important APIs/Data Structures
Provides `NV01_ROOT`, `NV_PROC_NAME_MAX_LENGTH`, and `NV0000_ALLOC_PARAMETERS`. The allocation parameters carry client process identity fields in the binary format expected by RM.

## Control Flow
There is no executable flow. Callers include the header, fill the allocation structure, and pass it through RM object allocation paths.

## Dependencies
Depends only on `nvrm/nvtypes.h` for fixed-width NVIDIA ABI types. The values are generated constants and must stay aligned with the R570 firmware interface.

## Integration Points
Used by R570 client/object creation code and the generic RM object allocator that wraps GSP RPC allocation calls.

## Risks
The header is small but ABI-sensitive: changing field width, name length, or object class values can corrupt client allocation requests. It also encodes process-name capacity, so truncation behavior must match RM expectations.

## Test/Build Signals
Compile-time inclusion is the main build signal. Runtime validation is successful creation of the internal/root RM client and absence of allocation-status errors from GSP RPCs.
