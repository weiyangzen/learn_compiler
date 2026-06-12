# Research: sources/linux/include/drm/gpu_scheduler.h

## Purpose
`gpu_scheduler.h` declares the DRM GPU scheduler framework for ordering jobs from entities onto hardware schedulers/rings with dependency fences, priority run queues, timeout handling, recovery callbacks, and pending job iteration.

## Important APIs/Data Structures
Important types are `enum drm_sched_priority`, `struct drm_sched_entity`, `struct drm_sched_rq`, `struct drm_sched_fence`, `struct drm_sched_job`, `enum drm_gpu_sched_stat`, `struct drm_sched_backend_ops`, `struct drm_gpu_scheduler`, `struct drm_sched_init_args`, and `struct drm_sched_pending_job_iter`. APIs initialize/finalize schedulers, stop/start queues, suspend/resume timeouts, queue immediate TDR, resubmit/fault, pick best scheduler, initialize/arm/push/cleanup jobs, add dependencies from fences/syncobjs/reservations/GEM objects, check dependencies, increase karma, initialize/flush/finalize/destroy entities, change priority, modify scheduler lists, and iterate pending jobs while stopped.

## Control Flow
Drivers create schedulers with backend ops, initialize entities for clients, initialize jobs, add dependencies, arm scheduler fences, and push jobs into entity queues. The scheduler selects entities by priority/runqueue policy, waits on dependencies, calls `prepare_job()` until no more fences block, calls `run_job()` to submit hardware work, tracks parent fences, and calls timeout/recovery callbacks when jobs exceed the timeout. Completion leads to `free_job()`.

## Dependencies
The header depends on DRM SPSC queues, DMA fences, completions, xarrays, workqueues, reservation objects, GEM objects, DRM files, rbtrees, spinlocks, atomics, and scoped guard/class macros.

## Integration Points
It integrates with DMA fence signaling, DRM syncobjs, implicit reservation dependencies, GEM object usage, driver reset/recovery logic, per-file client IDs, hardware rings, and load balancing across scheduler lists.

## Risks
Several comments flag locking ambiguities around entity scheduler lists and runqueue reads. `run_job()` fence ownership is subtle: the scheduler expects to inherit a reference. Deprecated resubmission can violate dma-fence rules. Timeout recovery differs sharply between firmware and hardware schedulers. Pending-job iteration requires the scheduler to be fully stopped.

## Test/Build Signals
Tests should cover scheduler init/fini, entity priority and scheduler-list changes, job dependency ordering, syncobj and reservation dependencies, fence signaling, timeout/TDR recovery, stop/start around reset, cancellation during fini, credit accounting, scheduler selection by score, and pending iteration assertions.
