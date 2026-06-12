# Research: sources/linux/drivers/gpu/drm/scheduler/tests/sched_tests.h

## Purpose
Defines the shared mock scheduler test interfaces used by DRM scheduler KUnit sources. It documents and exposes the fake scheduler, entity, and job objects plus lightweight helpers for submit, duration, and wait operations.

## Important APIs/data structures
Key structures are `drm_mock_scheduler`, `drm_mock_sched_entity`, and `drm_mock_sched_job`. The header declares constructor/destructor functions from `mock_scheduler.c` and flag bits such as `DRM_MOCK_SCHED_JOB_DONE`, `DRM_MOCK_SCHED_JOB_TIMEDOUT`, `DRM_MOCK_SCHED_JOB_DONT_RESET`, and `DRM_MOCK_SCHED_JOB_RESET_SKIPPED`.

## Control flow
Tests allocate a scheduler, create entities, create jobs, optionally set `duration_us`, and call `drm_mock_sched_job_submit()`. Waiting helpers observe either the scheduler fence's `scheduled` fence or the mock job completion.

## Dependencies
Includes KUnit, dma-fence, hrtimer, completion, list, mutex, atomic, ktime, and `drm/gpu_scheduler.h`.

## Integration points
It is the narrow contract between the mock backend and the actual KUnit cases. The inline `container_of()` helpers allow backend callbacks and tests to move between DRM base classes and mock wrappers.

## Risks
Inline helpers assume non-null initialized scheduler fence state. `drm_mock_sched_job_wait_scheduled()` asserts the job is not already marked done, so misuse after completion will fail tests directly.

## Test/build signals
Compile coverage comes from any source including this header in the scheduler tests. Runtime validation comes from all `drm_sched_basic_*` KUnit suites that create and submit mock jobs.
