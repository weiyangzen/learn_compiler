# Research: sources/linux/tools/lib/perf/tests/test-threadmap.c

## Purpose

`test-threadmap.c` validates libperf thread-map allocation, reference counting, PID initialization, PID mutation, and array-backed maps.

## Important APIs and Data Structures

The file uses `struct perf_thread_map`, `perf_thread_map__new_dummy()`, `perf_thread_map__new_array()`, `perf_thread_map__get()`, `perf_thread_map__put()`, `perf_thread_map__nr()`, `perf_thread_map__pid()`, and `perf_thread_map__set_pid()`. It defines a stderr-backed `libperf_print()` callback.

## Control Flow

`test_threadmap()` initializes libperf logging, creates and refcounts a dummy map, tests an array of ten dummy `-1` entries, fills a ten-element PID array, and tests an array initialized from that data. `test_threadmap_array()` checks map size, initial PID values, updates indexes one through nine, verifies index zero remains unchanged, verifies updated values, and releases the map.

## Dependencies

The file depends on `perf/threadmap.h`, internal test macros, stdio/stdarg logging, and local test declarations.

## Integration Points

`main.c` invokes this test. Evsel and evlist tests depend on the same thread-map behavior when targeting current threads, dummy threads, and forked child PIDs.

## Risks

Index zero is intentionally left unchanged during mutation checks, so regressions in `set_pid()` indexing are detectable. Refcount release must reach zero exactly once; imbalance warnings would point to ownership errors.

## Test and Build Signals

Successful execution confirms dummy maps and array maps allocate, report the requested size, preserve expected initial values, apply PID updates at the right indexes, and free cleanly through `put()`.
