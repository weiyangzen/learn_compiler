# Research: sources/linux/drivers/gpu/drm/i915/selftests/igt_live_test.c

## Purpose
Implements begin/end guards for live tests that require an idle GPU and no unexpected global or per-engine resets across the test body.

## Important APIs/Data Structures
- `igt_live_test_begin()`: records reset counters after idling each GT.
- `igt_live_test_end()`: flushes the GPU and compares reset counters.
- `struct igt_live_test`: state carrier declared in the header.

## Control Flow
Begin stores the i915 pointer, function name, test name, idles every GT, and snapshots global and per-engine reset counts. End calls `igt_flush_test()`, compares current reset counters against the snapshot, reports any unexpected reset, and returns `-EIO` on mismatch.

## Dependencies
Depends on i915 driver state, GT iteration/printing, engine reset counters, global reset counters, and `igt_flush_test()`.

## Integration Points
Used by live request and performance loops to isolate sub-measurements and detect device resets caused by a test case.

## Risks
If a test intentionally resets the GPU, it should not use this guard without accounting for the reset. Failure to call end loses reset detection and cleanup checking.

## Test/Build Signals
Runtime messages identify the function/test name and reset counts. Nonzero end result generally propagates as `-EIO`.
