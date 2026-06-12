# Research: sources/linux/drivers/gpu/drm/v3d/v3d_submit.c

## Purpose
Implements V3D userspace submission ioctls. It validates ioctl arguments, resolves BO handles, wires syncobj dependencies, allocates job objects, and pushes CL, TFU, CSD, and CPU jobs into the scheduler.

## Important APIs/Data Structures
- `v3d_submit_cl_ioctl()`, `v3d_submit_tfu_ioctl()`, `v3d_submit_csd_ioctl()`, and `v3d_submit_cpu_ioctl()` are the primary DRM ioctl entry points.
- `v3d_job_cleanup()` and `v3d_job_put()` centralize scheduler cleanup and kref release.
- `v3d_get_extensions()` parses V3D submit extensions including multi-sync and CPU job extension payloads.
- Helper structures include `v3d_submit_ext`, `v3d_timestamp_query_info`, `v3d_performance_query_info`, and indirect CSD state embedded in CPU jobs.

## Control Flow
- Each ioctl checks padding/flags, optionally parses extension chains, allocates one or more jobs, initializes scheduler entities, and looks up BOs from userspace handles.
- BO reservations are locked, implicit dependencies are attached, explicit syncobj waits are added, and dma-resv fences are published when jobs are armed.
- Compound submissions wire dependencies explicitly: BCL before RCL, render/CSD before cache clean, and CPU indirect CSD before the real CSD submission.
- Failure paths unwind jobs, BO references, reservation locks, perfmon refs, and multi-sync output syncobjs.

## Dependencies
- Uses DRM GEM lookup/reservation helpers, DMA reservation fences, DRM scheduler jobs, DRM syncobjs, V3D perfmon, V3D scheduler queues, and userspace copy helpers.

## Integration Points
- Produces the job objects consumed by `v3d_sched.c`.
- Shares tracepoints with `v3d_trace.h` and relies on V3D file private scheduler entities and stats from the driver open path.
- Connects UAPI structs from V3D DRM headers to kernel job and BO state.

## Risks
- Extension parsing mixes userspace pointers, syncobj references, and optional job side effects; partial failures must free only acquired resources.
- Reservation locking covers only BOs on the final externally visible job for some compound submissions, so dependency and fence ordering is critical.
- CPU job type zero is treated as missing, which makes enum layout part of the validation contract.

## Test/Build Signals
- Compile coverage comes from the V3D DRM build and UAPI structure consistency.
- Runtime signals include ioctl return codes, trace events for submit ioctls, syncobj signaling, dma-resv fence propagation, and IGT-style V3D submission tests.
