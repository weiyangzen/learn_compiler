# Research: sources/linux/tools/testing/selftests/sync/sync_wait.c

## Purpose
`sync_wait.c` validates waiting on a merged fence spanning multiple sw_sync timelines. It exercises cross-timeline merge behavior and verifies that a merged fence signals only after every constituent timeline reaches its required value.

## Important APIs/Data Structures
The file exports `test_fence_multi_timeline_wait()`. It uses arrays of timeline and fence fds, `sw_sync_fence_create()`, `sync_merge()`, `sync_wait()`, and sw_sync destroy helpers.

## Control Flow
The test creates multiple timelines and fences, merges those fences into a single aggregate fence, and checks that zero-timeout waits fail while any timeline remains behind. It advances timelines in sequence and verifies the merged fence remains active until all points are satisfied, then checks that waiting succeeds once the final timeline is incremented.

## Dependencies
It depends on `sync.c`, `sw_sync.h`, `synctest.h`, kernel support for sync-file merging across timelines, and a working debugfs sw_sync node.

## Integration Points
This test is the bridge between simple one-timeline tests and the stress cases. It establishes that the merged fence status model works for multiple independent timelines.

## Risks
Because the test uses real fd-backed timelines, early assertion failures may leave descriptors open until the forked child exits. The exact behavior is sensitive to sw_sync availability and to the kernel preserving one outstanding sync point per timeline in merged fences.

## Test/Build Signals
`sync_test.c` reports this as `test_fence_multi_timeline_wait`. Runtime success demonstrates that `poll()`-based waiting and `SYNC_IOC_MERGE` interact correctly across timelines.
