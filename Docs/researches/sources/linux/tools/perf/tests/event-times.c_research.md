# Research: sources/linux/tools/perf/tests/event-times.c

## Purpose
This test verifies that `PERF_FORMAT_TOTAL_TIME_ENABLED` and `PERF_FORMAT_TOTAL_TIME_RUNNING` match for a simple `cpu-clock:u` event under several attach modes.

## Important APIs and Data Structures
Attach helpers cover enable-on-exec workload, current thread disabled/enabled, and CPU 0 disabled/enabled. `test_times` owns evlist setup, event parsing, read format setup, attach/detach calls, busy loop, and counter reading.

## Control flow
`test__event_times` invokes `test_times` for five attach/detach combinations. Each case parses `cpu-clock:u`, opens it according to the mode, burns CPU cycles, detaches/disables, reads counts, and checks `ena == run`.

## Dependencies
It depends on perf evlist/evsel APIs, parse-events, thread maps, CPU maps, workload spawning, and permissions to open CPU events.

## Integration points
Registered as `DEFINE_SUITE("Event times", event_times)` and included in generic perf tests.

## Risks
CPU-wide attach can skip on `-EACCES`. `detach__disable` calls `evsel__enable`, which appears semantically surprising and should be read in context of the API behavior. Busy-loop duration is fixed and environment dependent.

## Test and Build Signals
Runtime signal is `perf test "Event times"` printing matching enabled/running times for each supported mode.
