# Research: sources/linux/tools/testing/selftests/sync/sync_fence.c

## Purpose
`sync_fence.c` tests one-timeline fence waiting and merging semantics. It verifies that fences remain unsignaled before their target timeline value, become signaled at the correct value, and that merged fences on one timeline collapse to the latest relevant sync point.

## Important APIs/Data Structures
The file exports `test_fence_one_timeline_wait()` and `test_fence_one_timeline_merge()`. It uses sw_sync timeline/fence helpers, `sync_wait()`, `sync_merge()`, and `sync_fence_count_with_status()` with `FENCE_STATUS_ACTIVE` and `FENCE_STATUS_SIGNALED`.

## Control Flow
The wait test creates one fence at timeline value `5`, verifies immediate zero-timeout waits time out at values `0` and `1`, increments by `4` to signal it, then checks zero-timeout waits succeed even after further timeline increments. The merge test creates three fences at values `1`, `2`, and `3`, merges them into `d`, verifies active counts, increments the timeline one step at a time, and asserts the merged fence signals only after the highest underlying point.

## Dependencies
It depends on the helper implementation in `sync.c`, sw_sync debugfs, kernel sync merge behavior, and `synctest.h` assertions.

## Integration Points
These tests validate assumptions used by the stress tests: timeline increments are monotonic, merged fences preserve the latest outstanding point per timeline, and status introspection accurately reports active/signaled state.

## Risks
Several active-count assertions in `test_fence_one_timeline_merge()` query `a` while messages refer to `b`, `c`, and `d`; this weakens coverage for those individual fds. Merge failure paths are not cleaned up before assertion returns.

## Test/Build Signals
The runner reports pass/fail for `test_fence_one_timeline_wait` and `test_fence_one_timeline_merge`. These tests require a functioning `SYNC_IOC_MERGE` and `SYNC_IOC_FILE_INFO` implementation.
