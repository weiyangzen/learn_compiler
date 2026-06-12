# Research: sources/linux/tools/testing/selftests/sync/sync_merge.c

## Purpose
`sync_merge.c` tests the degenerate merge case where a fence is merged with itself. It ensures the kernel returns a valid merged fence and that the result is not signaled until the original timeline reaches the fence point.

## Important APIs/Data Structures
The file exports `test_fence_merge_same_fence()`. It uses sw_sync timeline and fence helpers, `sync_merge()`, and `sync_fence_count_with_status()`.

## Control Flow
The test creates a timeline, creates one fence at value `5`, merges that fd with itself, and checks the merged fence is initially not signaled. It then increments the timeline by `5` and asserts exactly one signaled fence is reported for the merged result before closing both fds and the timeline.

## Dependencies
The test depends on sync helper wrappers, sw_sync debugfs, the sync-file merge ioctl, and the kselftest assertion macro from `synctest.h`.

## Integration Points
`sync_test.c` runs this after the one-timeline merge test. It provides focused coverage for duplicate-fence handling that the random merge stress test may not reliably exercise.

## Risks
The validity check after merge calls `sw_sync_fence_is_valid(fence)` rather than checking `merged`, so a bad merged fd could be missed until status query. The test does not inspect fence size, only signaled count.

## Test/Build Signals
A pass confirms that duplicate merge inputs do not create an immediately signaled or invalid merged fence. Failures point at sync merge semantics or helper fd validation gaps.
