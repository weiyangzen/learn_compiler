# Research: sources/linux/tools/testing/selftests/sync/sync_alloc.c

## Purpose
`sync_alloc.c` contains basic allocation tests for the sw_sync debugfs interface. It verifies that timelines and fences can be created and that fence creation fails for an invalid timeline fd.

## Important APIs/Data Structures
The file defines three kselftest functions: `test_alloc_timeline()`, `test_alloc_fence()`, and `test_alloc_fence_negative()`. It uses `sw_sync_timeline_create()`, `sw_sync_timeline_is_valid()`, `sw_sync_fence_create()`, `sw_sync_fence_is_valid()`, and the destroy helpers, with `ASSERT()` from `synctest.h`.

## Control Flow
The timeline test creates one timeline, validates the fd, then destroys it. The fence test creates a timeline, creates a fence named `allocFence` at value `1`, validates both fds, then closes both. The negative test creates a valid timeline but calls `sw_sync_fence_create(-1, ...)` and asserts the returned fence fd is negative.

## Dependencies
It depends on local sync helper headers and on the kernel exposing `/sys/kernel/debug/sync/sw_sync`. The assertions and kselftest result handling are provided by `synctest.h` and the runner in `sync_test.c`.

## Integration Points
`sync_test.c` runs these as the first three planned tests, making them a prerequisite signal before deeper wait, merge, and stress behavior is exercised.

## Risks
The negative test asserts `timeline > 0`, while fd `0` can technically be valid if stdin is closed before execution. In normal kselftest execution that is unlikely. Failed assertions return before cleanup, so a failing mid-test assertion can leak fds in the child process, though the process exits shortly after.

## Test/Build Signals
Pass output appears as `[RUN] test_alloc_timeline`, `[RUN] test_alloc_fence`, and `[RUN] test_alloc_fence_negative` from the forked runner. Failure indicates missing sw_sync support, permission problems, or broken ioctl behavior.
