# Research: sources/linux/tools/lib/perf/include/perf/threadmap.h

## Purpose

`threadmap.h` declares libperf's public thread-map API. A thread map describes the target PIDs/TIDs over which event selectors should be opened and read.

## Important APIs and Data Structures

The header forward-declares `struct perf_thread_map`. Creation APIs are `perf_thread_map__new_dummy()` and `perf_thread_map__new_array()`. Accessors and mutators include `perf_thread_map__set_pid()`, `perf_thread_map__comm()`, `perf_thread_map__nr()`, `perf_thread_map__pid()`, and `perf_thread_map__idx()`. Refcount APIs are `perf_thread_map__get()` and `perf_thread_map__put()`.

## Control Flow

Callers create a dummy map for wildcard/current use or create an array-backed map for explicit PIDs. They may set individual PIDs after allocation, pass the map to evsel or evlist open calls, and release it with `put()` once the events no longer need it.

## Dependencies

The header depends on `perf/core.h` and `sys/types.h` for `pid_t`. It deliberately hides the internal array layout from public users.

## Integration Points

`threadmap.c` implements allocation, refcounting, indexing, and communication string access. `test-threadmap.c`, `test-evsel.c`, and `test-evlist.c` use the API to target current threads, dummy maps, arrays, and forked child processes.

## Risks

The dummy `-1` PID has special meaning, while tests also set PID zero for the current process. Callers must not retain `comm` pointers beyond the map lifetime. Reference-count imbalance is checked at delete time and can expose ownership bugs.

## Test and Build Signals

`test_threadmap()` validates dummy map refcounting, array creation, PID initialization, PID updates, and final release. Evsel and evlist tests provide integration coverage by opening counters against thread maps.
