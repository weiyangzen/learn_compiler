# Research: sources/linux/drivers/gpu/drm/nouveau/nvkm/subdev/gsp/rm/r535/nvrm/engine.h

## Purpose
Defines r535 engine identity constants used to translate between RM, MC interrupt, NV2080, and Nouveau engine naming.

## Important APIs/data structures
The header provides `MC_ENGINE_IDX_*` constants, `RM_ENGINE_TYPE` enum values, `NV2080_ENGINE_TYPE_*` constants, range sizes, and helper macros such as `NV2080_ENGINE_TYPE_COPY(i)` and type predicates for COPY, NVENC, NVDEC, NVJPEG, and GR.

## Control flow
No executable flow is present. Runtime code switches over these constants to classify engines and compute instance IDs.

## Dependencies
Depends on `nvrm/nvtypes.h`. Consumers include GSP interrupt translation and FIFO RM engine translation.

## Integration points
`r535_gsp_xlat_mc_engine_idx()` maps `MC_ENGINE_IDX_*` values to Nouveau subdevice/engine types. `r570_fifo_xlat_rm_engine_type()` maps `RM_ENGINE_TYPE_*` to `NV2080_ENGINE_TYPE_*` and Nouveau engine instances.

## Risks
The file contains many parallel numbering schemes; confusing RM engine type, MC engine index, and NV2080 engine type can silently target the wrong engine. Range macros must be updated when firmware exposes more instances.

## Test/build signals
Build signals come from switch coverage in GSP/FIFO files. Runtime signals include correct interrupt routing, runlist engine discovery, and successful per-engine channel/object allocation.
