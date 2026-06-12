# Research: sources/linux/drivers/gpu/drm/etnaviv/etnaviv_drv.h

## Purpose
This header defines shared Etnaviv driver-private state, public cross-file function declarations, debug macros, and utility helpers used across the driver.

## Important APIs/Data Structures
`struct etnaviv_file_private` stores a context ID, per-file IOMMU context, and scheduler entities for each pipe. `struct etnaviv_drm_private` stores GPU pointers, shmem GFP mask, command-buffer suballocator, global IOMMU state, active context xarray, GEM object list and lock, and flop-reset payload buffer. The header declares GEM, PRIME, buffer, validation, and debugfs helper functions. Utility helpers are `size_vstruct` for overflow-safe variable-size allocations and `etnaviv_timeout_to_jiffies` for monotonic absolute timeout conversion.

## Control Flow
Most content is declarative. `size_vstruct` returns zero on overflow before computing a flexible-array allocation size. `etnaviv_timeout_to_jiffies` compares a UAPI monotonic timestamp against current monotonic time, returns zero for already expired deadlines, or converts the remaining interval to jiffies.

## Dependencies
The header depends on Linux IO, list, mm, sizes, time, xarray types, DRM driver/GEM definitions, Etnaviv UAPI, and DRM GPU scheduler types.

## Integration Points
All major Etnaviv implementation files include this header to share private state and function contracts. The ioctl layer allocates `etnaviv_file_private`; GEM and debugfs use `etnaviv_drm_private`; submit code uses timeout and allocation helpers.

## Risks
Because this header defines cross-module contracts, structure layout changes affect many files. `etnaviv_drm_private.gpu[]` and scheduler entity arrays must stay aligned with `ETNA_MAX_PIPES`. Timeout conversion assumes userspace deadlines are `CLOCK_MONOTONIC`, matching the documented UAPI behavior.

## Test/Build Signals
Build signals are broad: successful compilation of all Etnaviv sources using these declarations. Runtime signals include correct timeout behavior for wait ioctls, context IDs allocated through the xarray, and valid private state in debugfs and submit paths.
