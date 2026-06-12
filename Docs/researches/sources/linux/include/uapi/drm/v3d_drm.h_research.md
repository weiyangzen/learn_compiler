# Research: sources/linux/include/uapi/drm/v3d_drm.h

## Purpose
This header defines the Broadcom V3D DRM UAPI for command submission, BO management, parameter queries, compute/TFU jobs, CPU-assisted jobs, synchronization extensions, and performance monitoring.

## Important APIs/Data Structures
The ioctl set includes `SUBMIT_CL`, `WAIT_BO`, `CREATE_BO`, `MMAP_BO`, `GET_PARAM`, `GET_BO_OFFSET`, `SUBMIT_TFU`, `SUBMIT_CSD`, perfmon create/destroy/get-values/get-counter/set-global, and `SUBMIT_CPU`. `drm_v3d_extension` is the extensible linked-list base, with IDs for multi-sync, indirect CSD, timestamp queries, and performance-query CPU jobs. Submission structs include `drm_v3d_submit_cl`, `submit_tfu`, `submit_csd`, `submit_cpu`, `multi_sync`, `sem`, and CPU-query extension structs. BO and query structs include `drm_v3d_create_bo`, `mmap_bo`, `get_bo_offset`, `get_param`, and the perfmon records.

## Control Flow
Userspace creates BOs, receives per-fd GPU offsets, and submits render work as binner/render command-list pairs through `SUBMIT_CL`. TFU and CSD jobs use dedicated submit structs with BO handle arrays and in/out sync objects. Extensions can replace single syncobjs with arrays, attach timeline points, or add CPU jobs that rewrite indirect CSD dispatch counts or update timestamp/performance query buffers. Perfmons are created with counter lists and attached to jobs, then queried after explicit synchronization.

## Dependencies
The header includes `drm.h` and depends on DRM GEM, syncobj/timeline-syncobj behavior, V3D queue concepts, ioctl extension lists, and fixed-width Linux UAPI types. It assumes command lists and BO offsets are already meaningful to the V3D kernel driver and hardware version queried through `DRM_V3D_GET_PARAM`.

## Integration Points
V3D integrates with Mesa, DRM syncobjs, GEM mmap offsets, performance counter tooling, and queue-specific scheduler paths for bin/render/TFU/CSD/cache-clean/CPU work. Parameter queries expose feature support such as TFU, CSD, cache flush, perfmon, multi-sync, CPU queue, super pages, and reset counters.

## Risks
Submission validation is security-critical because command lists, BO handle arrays, syncobj arrays, and extension linked lists all originate in userspace. Cache-flush semantics require userspace to set the right flags when jobs dirty cachelines. Perfmon reads perform no implicit synchronization. Deprecated V3D 4.2 counter enums should not be used as the authoritative counter discovery path.

## Test/Build Signals
Signals include UAPI compilation, ioctl-number stability, Mesa build coverage, BO offset and mmap tests, CL/TFU/CSD submit validation, extension-chain parsing, multi-sync timeline tests, CPU-query BO-count validation, perfmon create/read/counter-description tests, and reset-counter feature queries.
