# Research: sources/linux/drivers/gpu/drm/msm/msm_syncobj.c

## Purpose
This file provides shared parsing and processing helpers for MSM syncobj input and output dependencies used by submit and VM_BIND ioctls.

## Important APIs/Data Structures
Public helpers are `msm_syncobj_parse_deps()`, `msm_syncobj_reset()`, `msm_syncobj_parse_post_deps()`, and `msm_syncobj_process_post_deps()`. Output dependencies use `struct msm_syncobj_post_dep`, holding a syncobj, timeline point, and optional `dma_fence_chain`.

## Control Flow
Input parsing allocates an array of syncobj pointers to reset, copies each descriptor from userspace with the configured stride, validates timeline support and flags, adds the dependency to the scheduler job, and stores syncobjs flagged for reset. Output parsing copies descriptors, validates flags and timeline support, allocates fence chains for timeline points, and takes syncobj references. Processing post dependencies either adds a timeline point or replaces the syncobj fence.

## Dependencies
It depends on DRM syncobj, DRM scheduler job dependency helpers, DMA fence chains, DRM file handle lookup, and MSM UAPI syncobj flags.

## Integration Points
`msm_gem_submit.c` and `msm_gem_vma.c` call these helpers for explicit synchronization. Cleanup of returned arrays is handled by ioctl callers after success or failure.

## Risks
Stride-based userspace copies must handle smaller descriptors safely but still validate flags. Timeline syncobjs require `DRIVER_SYNCOBJ_TIMELINE`. Error unwinding must free allocated fence chains and drop syncobj refs. Resetting input syncobjs after submit can clear fences visible to userspace.

## Test/Build Signals
Signals include submit/VM_BIND tests with binary syncobjs, timeline syncobjs, reset flags, invalid handles, invalid flags, and cleanup paths after partial parse failures.
