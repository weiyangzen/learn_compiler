# Research: sources/linux/drivers/gpu/drm/imagination/pvr_job.h

## Purpose
`pvr_job.h` declares the PowerVR scheduler job object and the public job submission/lifetime helpers used by queue and ioctl code.

## Important APIs/data structures
`struct pvr_job` embeds `drm_sched_job` and tracks a kref, UAPI job type, job ID, optional paired geometry/fragment job, CCCB/KCCB/done fences, device/context pointers, firmware command buffer and length, firmware CCB command type, optional HWRT data, and a PM reference flag. Public APIs include get/put helpers, PM ref helpers, dependency/CCCB fit/submit declarations, and `pvr_submit_jobs()`.

## Control flow
Submit ioctl code allocates and initializes `pvr_job` objects, queues arm them to obtain scheduler fences, scheduler callbacks query dependency and CCCB readiness through declared helpers, and release drops context/HWRT/queue/PM resources when the final reference goes away. Geometry jobs can hold a paired fragment job and vice versa for atomic firmware submission.

## Dependencies
The header depends on UAPI job definitions, kref, DRM GEM and GPU scheduler types, and PowerVR power helpers. It forward-declares context, device, file, HWRT data, and queue types to keep compile-time coupling controlled.

## Integration points
`pvr_job.c` implements creation and ioctl submission. Queue code uses the declared dependency, CCCB fit, and submit helpers. Power management interacts through inline PM ref get/release helpers so jobs can keep the GPU on while active.

## Risks
PM references must be paired through `has_pm_ref` to avoid both leaks and premature power-down. Paired jobs require careful lifetime handling because one job can hold a reference to the other. The command buffer is dynamically allocated and owned by the job release path.

## Test/build signals
Build signals include DRM scheduler API compatibility and type visibility for queue users. Runtime signals include correct final release of PM/context/HWRT references, scheduler dependency progress, and no warnings for lingering paired jobs.
