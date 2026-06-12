# Research: sources/linux/drivers/gpu/drm/scheduler/tests/Makefile

## Purpose

This Makefile declares the DRM scheduler KUnit test object composition. It builds mock scheduler support and basic scheduler tests into one test object when scheduler KUnit testing is enabled.

## Important APIs/Data Structures

- `drm-sched-tests-y` lists the test object parts: `mock_scheduler.o` and `tests_basic.o`.
- `obj-$(CONFIG_DRM_SCHED_KUNIT_TEST) += drm-sched-tests.o` enables the composite test object through Kbuild when the KUnit config option is selected.

## Control Flow

Kbuild evaluates this file only when the parent scheduler Makefile descends into `tests/`. With `CONFIG_DRM_SCHED_KUNIT_TEST` enabled, it compiles the mock scheduler and basic test source files and links them into `drm-sched-tests.o`.

## Dependencies

The file depends on the Kbuild system and `CONFIG_DRM_SCHED_KUNIT_TEST`. The listed test sources depend on the DRM scheduler core and KUnit infrastructure, but those source details are outside this work item.

## Integration Points

This is the build integration point for scheduler KUnit tests. It is reached from `drivers/gpu/drm/scheduler/Makefile` and produces the test object used by the kernel's KUnit runner.

## Risks

If new scheduler test files are added but not listed in `drm-sched-tests-y`, they will not build or run. If the config gate diverges from the parent Makefile, tests may be unreachable or built unexpectedly.

## Test/Build Signals

Successful KUnit-enabled builds should compile `mock_scheduler.o`, `tests_basic.o`, and `drm-sched-tests.o`. Runtime validation is the KUnit suite executing under `CONFIG_DRM_SCHED_KUNIT_TEST`.
