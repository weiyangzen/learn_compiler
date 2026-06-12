# Research: sources/linux/drivers/gpu/drm/imagination/pvr_sync.h

## Purpose
This header declares the synchronization helper API and signal-tracking structure used by PowerVR job submission.

## Important APIs/Data Structures
- `struct pvr_sync_signal`: records a syncobj handle, timeline point, syncobj reference, optional fence chain, and current/new fence.
- Signal-array lifecycle and mutation APIs: collect, update, push, and cleanup.
- `pvr_sync_add_deps_to_job()` for adding wait operations to a DRM scheduler job.

## Control Flow
Callers initialize an xarray externally, collect signal ops before job creation, add wait dependencies to each job, update signal entries with produced done fences, push final fences to syncobjs, and finally cleanup the array.

## Dependencies
- UAPI `pvr_drm.h` for sync operation definitions.
- Forward-declared DRM file, scheduler job, xarray, and `pvr_file` types.
- Implemented by `pvr_sync.c`.

## Integration Points
- Provides the submission-time bridge between PowerVR queue jobs and DRM syncobj/timeline synchronization.
- The cached signal array lets later jobs in one submission wait on earlier jobs without reading stale syncobj state.

## Risks
- The API assumes caller-owned xarray lifetime and correct cleanup.
- `struct pvr_sync_signal` exposes reference-bearing pointers, so external code must not free or mutate them outside helper rules.
- Timeline and regular syncobj behavior differ based on `point` and sync op flags.

## Test/Build Signals
- Compile checks users include the right prototypes.
- Runtime behavior is exercised by job submission synchronization; no dedicated local tests are listed.
