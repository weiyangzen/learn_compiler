# Research: sources/linux/tools/lib/perf/threadmap.c

## Purpose

`threadmap.c` implements libperf's thread-map allocation, mutation, lookup, and reference-count lifecycle. Thread maps provide the PID dimension used when opening perf events.

## Important APIs and Data Structures

Implemented functions include `perf_thread_map__realloc()`, `perf_thread_map__set_pid()`, `perf_thread_map__comm()`, `perf_thread_map__new_array()`, `perf_thread_map__new_dummy()`, `perf_thread_map__get()`, `perf_thread_map__put()`, `perf_thread_map__nr()`, `perf_thread_map__pid()`, and `perf_thread_map__idx()`. Internal `perf_thread_map__reset()` clears new slots and sets `err_thread` to `-1`, while `perf_thread_map__delete()` frees per-thread `comm` strings and the map.

## Control Flow

Allocation sizes the structure plus a flexible map array, clears newly added elements, initializes PIDs from the provided array or `-1`, sets `nr`, and starts the refcount at one. `get()` increments the refcount. `put()` decrements it and deletes the map at zero. Accessors handle null maps as a single dummy thread in selected cases.

## Dependencies

The file depends on public and internal threadmap headers, Linux refcount and zalloc-style helpers, `stdlib`, `string.h`, assertions, warnings, and `stdio`.

## Integration Points

`threadmap.h` exposes the public calls. `test-threadmap.c` validates the implementation directly, while evsel and evlist tests use it to target current and child processes.

## Risks

Null maps are treated as one dummy thread by `nr()` and `pid()`, so callers must understand that absence of a map is not always an error. `perf_thread_map__realloc()` is only intended for growth. Communication strings are freed on delete and must not be shared without ownership discipline.

## Test and Build Signals

`test_threadmap()` covers dummy allocation, array initialization, set/get behavior, and reference-count release. Build success confirms internal struct fields match the implementation's flexible allocation pattern.
