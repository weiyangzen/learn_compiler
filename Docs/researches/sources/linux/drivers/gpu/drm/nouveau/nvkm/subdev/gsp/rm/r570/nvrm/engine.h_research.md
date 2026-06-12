# Research: sources/linux/drivers/gpu/drm/nouveau/nvkm/subdev/gsp/rm/r570/nvrm/engine.h

## Purpose
Defines the R570 RM engine namespace, including MC engine indices, RM engine types, and engine-list query structures used to map firmware engine identities to Nouveau engines.

## Important APIs/Data Structures
Important constants include `MC_ENGINE_IDX_*` for GSP, display, FIFO, CE, GR, NVDEC, NVENC, NVJPEG, OFA, and many fault/perf engines. It also defines RM engine type values and masks used by engine discovery/control parameters.

## Control Flow
The header is declarative. Runtime users receive engine indices or capabilities from RM and compare them against these constants, notably in `r570_gsp_xlat_mc_engine_idx` and engine-construction paths.

## Dependencies
Depends on `nvrm/nvtypes.h`. Its values are firmware ABI, not local policy.

## Integration Points
Consumed by R570 GSP, FIFO, GR, and engine helper code to translate between RM-owned engine enumeration and Nouveau subdev instances.

## Risks
Off-by-one errors in ranges such as CE0..CE19, NVDEC0..NVDEC7, or OFA0..OFA1 can misroute faults or construct the wrong engine instance. Aliases like NVJPEG/NVJPG and NVDEC/BSP must be kept intentional.

## Test/Build Signals
Compile-time references validate symbol availability. Runtime signals are correct engine discovery, fault attribution, and successful RM allocations for per-engine objects.
