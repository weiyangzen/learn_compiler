# Research: sources/linux/drivers/gpu/drm/imagination/pvr_job.c

## Purpose
`pvr_job.c` implements userspace job submission: it creates scheduler jobs, validates job types and contexts, translates command streams into firmware commands, prepares sync dependencies and signal fences, locks involved firmware objects, links geometry/fragment pairs, updates DMA reservations, and pushes jobs to queues.

## Important APIs/data structures
The exported APIs are `pvr_job_put()` and `pvr_submit_jobs()`. Important internals include command initializers for geometry, fragment, compute, and transfer jobs; `struct pvr_job_data` for pairing jobs with sync ops; reservation-lock helpers; `can_combine_jobs()` and `pvr_jobs_link_geom_frag()` for atomic geometry/fragment submission; and the release path that drops HWRT/context/queue/PM resources.

## Control flow
`pvr_submit_jobs()` copies the user job array, allocates job-data entries, creates each `pvr_job`, copies sync ops, flushes deferred MMU work, initializes a DRM exec context and signal xarray, prepares sync dependencies and done fences, locks context/HWRT firmware objects, links eligible geometry-to-fragment pairs, adds reservation fences, pushes jobs to queues, publishes signal fences, and then drops setup references. Job creation validates command streams, context type, optional HWRT handles, UAPI flags, converts command streams with `pvr_stream_process()`, initializes queue scheduler state, and assigns job IDs.

## Dependencies
The file depends on context lookup, HWRT lookup, firmware address helpers, queue scheduler helpers, MMU flush, power references, sync object helpers, stream processing definitions, DRM scheduler, DRM exec, DMA reservations, xarrays, and UAPI submit-job structures.

## Integration points
Geometry and fragment commands embed HWRT firmware addresses produced by `pvr_hwrt.c`. Context queue selection and queue push operations hand work to DRM scheduler callbacks outside this file. Sync operations interoperate with DRM syncobj/fence handling through `pvr_sync`. Firmware command payloads are later written to client CCBs by queue submission logic.

## Risks
After signal fences are exposed, the code assumes subsequent operations cannot fail; new code must preserve that boundary. Geometry/fragment pairing depends on an explicit scheduled-fence dependency and same context/HWRT, and adjusts KCCB fencing ownership. Reservation locking must include all context and HWRT firmware objects to avoid concurrent queue updates. Error paths mutate `args->jobs.count` during partial setup, so cleanup counts must remain correct. Job release warns if `paired_job` is still set, indicating queue cleanup must break pairs.

## Test/build signals
Build signals include scheduler, DRM exec, sync, stream definition, and FWIF command compatibility. Runtime signals include rejection of invalid job flags/context/HWRT combinations, correct sync dependency waits and signal fence publication, successful MMU flush before queueing, geometry/fragment pair submission ordering, and no job ID leaks or paired-job warnings on release.
