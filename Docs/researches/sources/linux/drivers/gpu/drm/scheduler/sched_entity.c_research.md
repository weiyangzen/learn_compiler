# Research: sources/linux/drivers/gpu/drm/scheduler/sched_entity.c

## Purpose

This file implements DRM scheduler entities: per-client software queues that feed jobs into scheduler run queues. It handles entity initialization, scheduler selection, priority changes, dependency waiting, job queue push/pop, entity flush/fini/destroy, process-kill cleanup, and guilty-entity error propagation.

## Important APIs/Data Structures

- Public APIs include `drm_sched_entity_init`, `drm_sched_entity_modify_sched`, `drm_sched_entity_error`, `drm_sched_entity_flush`, `drm_sched_entity_fini`, `drm_sched_entity_destroy`, `drm_sched_entity_set_priority`, and `drm_sched_entity_push_job`.
- Internal helpers include `drm_sched_entity_is_idle`, `drm_sched_entity_kill`, `drm_sched_entity_wakeup`, `drm_sched_entity_add_dependency_cb`, `drm_sched_job_dependency`, `drm_sched_entity_pop_job`, and `drm_sched_entity_select_rq`.
- Key entity state includes `job_queue` (`spsc_queue`), `rq`, `sched_list`, `num_sched_list`, `priority`, `dependency`, `last_scheduled`, `entity_idle`, `guilty`, `last_user`, `stopped`, and FIFO scheduling tree node metadata.

## Control Flow

Initialization zeroes the entity, selects an initial run queue when possible, initializes the SPSC job queue and completion, and allocates two fence contexts for scheduled/finished fences. Pushing a job records trace data, increments scheduler score, timestamps the job, pushes it into the SPSC queue, adds the entity to its run queue if it was previously empty, optionally updates FIFO ordering, and wakes the scheduler.

When the scheduler asks for work, `drm_sched_entity_pop_job()` peeks the first queued job and resolves dependencies. Dependencies come first from the job's xarray and then from the driver `prepare_job` callback. If a dependency is unsignaled, a fence callback is installed and the scheduler is woken when it completes. Once dependencies are clear, the job is dequeued, the entity's `last_scheduled` fence is updated, FIFO ordering is refreshed from the next queued job, and the job's back-pointer to the entity is cleared.

Flush and teardown wait until the entity becomes idle, then kill pending jobs when the owning process exits via SIGKILL or when `fini` forcefully removes remaining work. The kill path waits for dependencies in order, signals unsubmitted scheduler fences with `-ESRCH`, and frees jobs through the scheduler backend.

## Dependencies

This file depends on `drm/gpu_scheduler.h`, `drm/spsc_queue` through entity queue helpers in `sched_internal.h`, DMA fences, xarrays for dependency storage, completions, workqueues, current task metadata, and the scheduler run-queue helpers implemented in `sched_main.c`.

## Integration Points

Drivers create an entity for a command submission context, initialize jobs against it, arm jobs, add dependencies, and submit them through `drm_sched_entity_push_job()`. The scheduler core calls `drm_sched_entity_pop_job()` and `drm_sched_entity_select_rq()` while selecting work. The fence code supplies scheduler fences for jobs. Tracepoints report queueing and dependencies.

## Risks

The entity code is concurrency-sensitive. Incorrect locking around `entity->rq`, run-queue membership, `last_scheduled`, or FIFO RB-tree updates can race with scheduler selection or scheduler migration. Dependency handling must avoid self-deadlocks, correctly pipeline same-scheduler fences, and release all fence references. Kill and flush paths must not free a job still referenced by dependency callbacks or hardware completion. Drivers must obey the documented common-lock requirement around job arm and push when changing scheduler lists.

## Test/Build Signals

Build signals come from the `gpu-sched` object. Runtime signals include jobs leaving entity queues in order, scheduler wakeups after dependency completion, no leaks on entity destroy, correct cancellation for guilty or killed entities, and correct behavior under RR/FIFO policy. KUnit scheduler tests and driver command-submission tests should cover empty-queue selection, dependency waits, scheduler migration, priority changes, and teardown while jobs are pending.
