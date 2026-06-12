# Research: sources/linux/drivers/gpu/drm/nouveau/nvkm/subdev/gsp/rm/r535/nvrm/nvenc.h

## Purpose
Defines the r535 NVENC/MSENC allocation payload.

## Important APIs/data structures
`NV_MSENC_ALLOCATION_PARAMETERS` contains `size`, `prohibitMultipleInstances`, and `engineInstance`.

## Control flow
No executable logic is present. The payload is zero-initialized by allocation helpers, filled by the NVENC adapter, and sent to GSP-RM.

## Dependencies
Depends on `nvrm/nvtypes.h` and engine instance mapping from FIFO/GSP discovery.

## Integration points
Used directly by `r535/nvenc.c` as the class-specific allocation parameters for the `.nvenc` RM engine API.

## Risks
Firmware naming mixes MSENC and NVENC; wrong class/instance mapping can allocate the wrong encoder. ABI expansion would require the adapter to initialize new required fields.

## Test/build signals
Build signal is successful NVENC adapter compilation. Runtime signal is successful encoder object allocation and no RM allocation status failures.
