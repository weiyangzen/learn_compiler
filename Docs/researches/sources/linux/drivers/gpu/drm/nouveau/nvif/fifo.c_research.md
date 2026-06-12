# Research: sources/linux/drivers/gpu/drm/nouveau/nvif/fifo.c

## Purpose
Caches device runlist information and maps engines to runlist bitmasks.

## Important APIs/data structures
Exports `nvif_fifo_runlist()`. Internal `nvif_fifo_runlists()` allocates a trailing-overlap query buffer for `NV_DEVICE_HOST_RUNLISTS` and per-runlist `NV_DEVICE_HOST_RUNLIST_ENGINES` data.

## Control flow
The first runlist query allocates and fills device runlist cache from `NV_DEVICE_V0_INFO`; later calls reuse it. `nvif_fifo_runlist()` scans cached runlists and returns a bitmask of runlists containing the requested engine mask.

## Dependencies
Depends on NVIF device info methods and the `struct nvif_device` runlist cache fields.

## Integration points
Channel and engine scheduling setup can use this to select eligible runlists for engines.

## Risks
The fixed query buffer supports 64 runlists; hardware exposing more would require format changes. Cache invalidation is absent, assuming runlist topology is static after device creation.

## Test/build signals
Runtime signals include correct nonzero runlist masks for graphics/copy engines and no repeated allocations after the first query.
