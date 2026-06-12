# Research: sources/linux/drivers/gpu/drm/xe/xe_query.c

## Purpose
Implements the `DRM_IOCTL_XE_DEVICE_QUERY` dispatcher and query handlers for engine lists, memory regions, configuration, GT topology, hardware config, engine cycles, firmware versions, OA units, PXP status, and EU stall capabilities.

## Important APIs/Data Structures
- `xe_query_ioctl()` validates query ids and dispatches through `xe_query_funcs[]`.
- Query handlers use uAPI structs such as `drm_xe_device_query`, `drm_xe_query_engines`, `drm_xe_query_mem_regions`, `drm_xe_query_config`, `drm_xe_query_gt_list`, and `drm_xe_query_pxp_status`.
- `query_engine_cycles()` maps user clock ids to kernel time functions and reads engine timestamp registers under forcewake.

## Control Flow
Each query follows the standard size-probe pattern: if `query->size == 0`, report the required size; otherwise require an exact size and copy results to userspace. The dispatcher rejects extensions/reserved fields and uses `array_index_nospec()` before indexing the function table. Individual handlers gather data from GTs, engines, TTM managers, firmware state, topology masks, OA units, or PXP readiness.

## Dependencies
Depends on DRM Xe uAPI, TTM placement/resource managers, GuC hwconfig, topology, OA, PXP, EU stall, forcewake, MMIO engine timestamp registers, firmware version structures, and SR-IOV mode checks.

## Integration Points
This is the user-facing query ioctl backend. It integrates with PXP via `xe_pxp_get_readiness_status()`, with OA discovery, firmware loading state, engine enumeration, and memory manager accounting.

## Risks
Exact-size ABI validation means struct size changes must be coordinated with uAPI. User copy failures return `-EFAULT`; unsupported SR-IOV VF engine cycle queries return `-EOPNOTSUPP`. Timestamp reads depend on forcewake and careful upper/lower register sampling.

## Test/Build Signals
Build coverage comes from Xe ioctl compilation. Runtime signals are successful userspace query calls, including size-probe then data retrieval for every supported query id, and negative tests for reserved fields and invalid ids.
