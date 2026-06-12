# Research: sources/linux/drivers/gpu/drm/nouveau/nvkm/subdev/gsp/rm/r535/nvrm/nvjpg.h

## Purpose
Defines the r535 NVJPG/NVJPEG allocation payload.

## Important APIs/data structures
`NV_NVJPG_ALLOCATION_PARAMETERS` contains `size`, `prohibitMultipleInstances`, and `engineInstance`.

## Control flow
The header is declarative. `r535_nvjpg_alloc()` fills the structure and commits it through the RM allocation helper.

## Dependencies
Depends on `nvrm/nvtypes.h`. Instance values come from RM/Nouveau engine translation.

## Integration points
Used directly by `r535/nvjpg.c` and indirectly by the r535 API table's `.nvjpg` engine adapter.

## Risks
NVJPG/NVJPEG naming and instance counts must match RM's engine table. Defaulted `prohibitMultipleInstances` may need revisiting for future firmware changes.

## Test/build signals
Build signal is successful NVJPG adapter compilation. Runtime signal is successful allocation of each advertised JPEG engine instance.
