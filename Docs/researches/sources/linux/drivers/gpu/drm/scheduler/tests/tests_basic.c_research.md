# Research: sources/linux/drivers/gpu/drm/scheduler/tests/tests_basic.c

## Purpose
Provides KUnit coverage for core DRM scheduler behavior using the mock backend. It validates basic submit/complete behavior, entity cleanup, cancellation, timeout handling, priority handling, scheduler reassignment, and credit limiting.

## Important APIs/data structures
Uses `drm_mock_sched_*` helpers, `drm_sched_job_add_dependency()`, `drm_sched_entity_set_priority()`, `drm_sched_entity_modify_sched()`, and KUnit suite/case registration. `drm_sched_basic_params` drives parameterized queue-depth/entity/dependency cases.

## Control flow
Suite init creates a mock scheduler with either infinite timeout or `MOCK_TIMEOUT`. Test cases submit jobs, wait for scheduled or finished fences, advance the mock timeline, or rely on duration timers. Slow tests keep mutating priorities or entity scheduler lists while queued jobs complete.

## Dependencies
Depends on `sched_tests.h`, KUnit parameterization, DRM scheduler core, Linux delay helpers, and the mock backend file.

## Integration points
The file is registered through `kunit_test_suites()` and exercises public DRM scheduler APIs through a test-only backend rather than touching production GPU drivers.

## Risks
Timing-sensitive assertions use jiffy timeouts and microsecond job durations, so very slow or heavily instrumented kernels can expose flakiness. Some tests are intentionally marked slow.

## Test/build signals
Expected suite names include `drm_sched_basic_tests`, `drm_sched_basic_timeout_tests`, `drm_sched_basic_cancel_tests`, `drm_sched_basic_priority_tests`, `drm_sched_basic_modify_sched_tests`, and `drm_sched_basic_credits_tests`.
