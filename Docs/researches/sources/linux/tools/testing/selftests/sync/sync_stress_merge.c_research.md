# Research: sources/linux/tools/testing/selftests/sync/sync_stress_merge.c

## Purpose
`sync_stress_merge.c` stress-tests random merging across many sw_sync timelines. It checks that a large merged fence contains one effective sync point per participating timeline and signals only after all tracked latest points are satisfied.

## Important APIs/Data Structures
The exported test is `test_merge_stress_random_merge()`. It uses `timeline_count = 32`, `merge_count = 1024 * 32`, arrays of timeline fds and `fence_map`, plus `rand()`-generated timeline offsets and sync-point values.

## Control Flow
The test seeds `rand()` with `time(NULL)`, creates 32 timelines, starts with a fence at timeline 0/value 0, then repeatedly creates random fences and merges each into the accumulated fence. `fence_map` records the maximum sync point seen per timeline. After merging, the test counts used timelines, checks `sync_fence_size()` against that count, then increments each timeline to its recorded maximum while ensuring the aggregate fence does not signal early. A final wait must succeed.

## Dependencies
It depends on stdlib randomness, sync helper wrappers, sw_sync debugfs, and sync-file merge compression by timeline.

## Integration Points
This is the broadest merge coverage in the sync suite and validates assumptions from `sync_fence.c` and `sync_wait.c` under random ordering and repeated merge/destroy cycles.

## Risks
The random seed makes exact coverage non-reproducible unless failures are externally logged with the seed. Large random sync-point values are passed directly to `sw_sync_timeline_inc()` later as increments, not deltas from current timeline values, which assumes the chosen sequence still reaches or exceeds all needed points. High merge count can expose fd or kernel resource pressure.

## Test/Build Signals
Pass indicates merged fence size and signal timing remain consistent after 32k random merges. A mismatch in `sync_fence_size()` is a strong signal of merge coalescing or introspection regressions.
