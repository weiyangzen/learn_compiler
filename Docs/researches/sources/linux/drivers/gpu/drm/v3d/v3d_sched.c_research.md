# Research: sources/linux/drivers/gpu/drm/v3d/v3d_sched.c

## Purpose
Implements the Broadcom V3D DRM scheduler backend. It maps DRM GPU scheduler jobs onto V3D hardware queues for binning, rendering, TFU, CSD, cache clean, and CPU-side helper work, while collecting per-client and global queue statistics.

## Important APIs/Data Structures
- `v3d_sched_init()` and `v3d_sched_fini()` create and tear down one `drm_gpu_scheduler` per V3D queue.
- `v3d_stats_alloc()`, `v3d_stats_release()`, and the job stats helpers update runtime and completed-job counters guarded by seqcount state.
- Backend ops tables (`v3d_bin_sched_ops`, `v3d_render_sched_ops`, `v3d_tfu_sched_ops`, `v3d_csd_sched_ops`, `v3d_cache_clean_sched_ops`, `v3d_cpu_sched_ops`) bind queue-specific `run_job`, timeout, and free callbacks.
- CPU job helpers handle indirect CSD rewriting, timestamp queries, performance query reset/copy, and query result copies through BO mappings and syncobjs.

## Control Flow
- Scheduler callbacks convert `drm_sched_job` to the V3D job subtype, check cancellation, create an IRQ fence, set `active_job`, trace submission, start stats, and write queue registers that kick hardware.
- CPU and cache-clean queues run synchronously: they perform memory or query operations immediately, update stats, and return no hardware fence.
- Timeout callbacks either defer reset if CL/CSD progress is visible in hardware registers or stop all schedulers, reset the GPU, resubmit jobs, and restart scheduling.

## Dependencies
- Uses DRM scheduler, DMA fences, syncobj APIs, kref, seqcount, local clock, V3D MMIO register macros, perfmon helpers, cache helpers, and V3D tracepoints.

## Integration Points
- Consumes jobs built by `v3d_submit.c` and queue objects owned by `struct v3d_dev`.
- Updates sysfs-visible queue stats read by `v3d_sysfs.c` and emits trace events defined in `v3d_trace.h`.
- Interacts with reset, IRQ fence signaling, and perfmon state used by the wider V3D driver.

## Risks
- Timeout and reset paths touch every scheduler and active job; missed locking around `active_job` or queue progress checks can cause stale job state or repeated resets.
- CPU query jobs map BO memory and manipulate syncobjs; offset validation must already be correct at submission time.
- Stats use seqcount and `local_clock()` under preemption control, so readers must use the matching stats access pattern.

## Test/Build Signals
- Builds when the V3D driver object list includes this file and DRM scheduler support is present.
- Runtime signals include V3D tracepoints, sysfs `gpu_stats`, successful job completion fences, and timeout recovery behavior.
