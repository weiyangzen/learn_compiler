# Research: sources/linux/drivers/gpu/drm/imagination/pvr_sync.c

## Purpose
This file manages PowerVR job synchronization through DRM syncobjs, timeline syncobjs, DMA fences, and GPU scheduler dependencies.

## Important APIs/Data Structures
- `pvr_sync_signal_array_collect_ops()`: collects signal operations into an xarray and resolves syncobj handles.
- `pvr_sync_signal_array_update_fences()`: replaces collected signal fences with a job completion fence.
- `pvr_sync_signal_array_push_fences()`: publishes final fences back to syncobjs or timeline chains.
- `pvr_sync_add_deps_to_job()`: turns wait operations into scheduler dependencies.
- `struct pvr_sync_signal`: cached handle/point, syncobj, fence, and optional timeline chain.

## Control Flow
Signal collection validates sync op flags, deduplicates handle/point pairs in an xarray, allocates a timeline chain when needed, stores the current fence, and keeps the syncobj referenced. After jobs are created, update swaps in the job done fence. Push then writes regular syncobjs via `drm_syncobj_replace_fence()` or timeline points via `drm_syncobj_add_point()`. Wait operations are resolved to either cached signal fences from the same batch or existing syncobj fences, then added to the DRM scheduler job.

## Dependencies
- UAPI `drm_pvr_sync_op` flags and masks.
- DRM syncobj, GPU scheduler, and DMA fence unwrap APIs.
- `pvr_queue_fence_is_ufo_backed()` to treat native PowerVR fences specially.
- Linux xarray for signal collection.

## Integration Points
- Job submission code uses the signal array to coordinate multiple jobs in one ioctl.
- Native UFO-backed scheduler fences are converted to scheduled-fence dependencies so firmware waits can handle actual completion.
- Cleanup must be called to drop syncobj, fence, and chain references.

## Risks
- Sync op validation is strict: regular syncobjs must use value zero, and unknown flags fail with `-EINVAL`.
- Timeline chain ownership transfers in `pvr_sync_signal_array_push_fences()`; cleanup assumes `chain` is NULL afterward.
- Native fence unwrapping has mixed dependency handling; reference ownership must remain balanced.
- Missing `pvr_sync_signal_array_update_fences()` before push would publish stale or NULL fences.

## Test/Build Signals
- Build coverage verifies DRM scheduler/syncobj API usage.
- Runtime signals include `-EINVAL` for malformed sync ops, syncobj lookup failures, and scheduler dependency failures.
- No dedicated tests are present in the listed files.
