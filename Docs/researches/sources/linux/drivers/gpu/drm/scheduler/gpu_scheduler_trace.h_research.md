# Research: sources/linux/drivers/gpu/drm/scheduler/gpu_scheduler_trace.h

## Purpose

This header defines stable tracepoints for the DRM GPU scheduler. It exposes observability around queued jobs, running jobs, completed jobs, dependency addition, and unschedulable dependency waits.

## Important APIs/Data Structures

- `TRACE_SYSTEM gpu_scheduler` and `TRACE_INCLUDE_FILE gpu_scheduler_trace` configure tracepoint generation.
- `DECLARE_EVENT_CLASS(drm_sched_job, ...)` defines the common payload for queue and run events: scheduler name, queued job count, hardware credit count, device name, fence context/sequence, and DRM client ID.
- `DEFINE_EVENT(drm_sched_job, drm_sched_job_queue, ...)` and `DEFINE_EVENT(drm_sched_job, drm_sched_job_run, ...)` instantiate common events.
- `TRACE_EVENT(drm_sched_job_done, ...)` records finished fence context and sequence.
- `TRACE_EVENT(drm_sched_job_add_dep, ...)` and `TRACE_EVENT(drm_sched_job_unschedulable, ...)` record job-fence dependencies.

## Control Flow

The header is included by scheduler implementation files. `sched_main.c` defines `CREATE_TRACE_POINTS` before including it, causing the tracepoint definitions to be emitted once. Runtime scheduler paths call `trace_drm_sched_job_queue`, `trace_drm_sched_job_run`, `trace_drm_sched_job_done`, `trace_drm_sched_job_add_dep`, and `trace_drm_sched_job_unschedulable` at queue, submit, finish, and dependency wait sites.

## Dependencies

The trace events depend on `struct drm_sched_job`, `struct drm_sched_entity`, `struct drm_sched_fence`, `struct drm_gpu_scheduler`, `struct dma_fence`, and `spsc_queue_count()`. They require jobs to have been armed before trace use because the trace payload reads `sched_job->sched` and `sched_job->s_fence`.

## Integration Points

The header integrates with Linux ftrace through `<trace/define_trace.h>`. It is part of the scheduler's user-visible tracing ABI: the header explicitly treats the named trace events as stable uAPI. Tools that analyze GPU scheduling latency, queue depth, fence dependencies, or client attribution can consume these events.

## Risks

Because the events are stable uAPI, changing field names, meanings, or print formats can break tracing tools. Trace calls before `drm_sched_job_arm()` would dereference uninitialized scheduler or fence state. The payload reads queue and atomic credit counts, so values are snapshots rather than serialized scheduler state.

## Test/Build Signals

Build signals include successful tracepoint generation from `sched_main.c` and no duplicate `CREATE_TRACE_POINTS` definitions. Runtime signals include visible events under the `gpu_scheduler` trace system and correct fence/client/device attribution when jobs are queued, run, blocked on dependencies, and completed.
