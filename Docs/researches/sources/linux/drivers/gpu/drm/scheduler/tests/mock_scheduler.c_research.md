# Research: sources/linux/drivers/gpu/drm/scheduler/tests/mock_scheduler.c

## Purpose
Implements the fake GPU backend used by DRM scheduler KUnit tests. It creates mock schedulers, entities, jobs, hardware fences, and a controllable execution timeline so tests can exercise scheduling behavior without real hardware.

## Important APIs/data structures
Exports `drm_mock_sched_new()`, `drm_mock_sched_fini()`, `drm_mock_sched_entity_new()`, `drm_mock_sched_entity_free()`, `drm_mock_sched_job_new()`, and `drm_mock_sched_advance()`. It uses `drm_sched_backend_ops`, `dma_fence_ops`, `struct drm_mock_scheduler`, `struct drm_mock_sched_entity`, and `struct drm_mock_sched_job`.

## Control flow
Jobs are initialized through `drm_sched_job_init()`, armed by helpers in the header, and run by `mock_sched_run_job()`. That callback creates a hardware fence, appends the job to `job_list`, and optionally arms an hrtimer based on `duration_us`. Completion is either timer-driven or forced by `drm_mock_sched_advance()`. Timeout and cancellation callbacks signal the fence with `-ETIMEDOUT` or `-ECANCELED`.

## Dependencies
Depends on KUnit allocation/assert helpers, DRM GPU scheduler core, dma-fence, hrtimers, spinlocks, completions, and list management.

## Integration points
This file is the backend for `tests_basic.c` and shares structure declarations and inline submit/wait helpers through `sched_tests.h`.

## Risks
The fake timeline completes strictly in submission order and cannot model real multi-ring behavior. Fence reference balancing across scheduler callbacks is delicate, especially timeout and cancel paths.

## Test/build signals
Built as part of the DRM scheduler KUnit test module. Passing signals are the suites in `tests_basic.c`, particularly timeout, cancellation, priority, scheduler migration, and credit-limit cases.
