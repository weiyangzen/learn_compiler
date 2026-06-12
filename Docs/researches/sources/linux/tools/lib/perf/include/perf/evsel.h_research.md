# Research: sources/linux/tools/lib/perf/include/perf/evsel.h

## Purpose

`evsel.h` declares libperf's public event-selector API. A perf evsel represents one `perf_event_attr` plus the per-CPU/per-thread file descriptors, mmap state, and read helpers needed to operate that event.

## Important APIs and Data Structures

`struct perf_counts_values` stores read results as named fields `val`, `ena`, `run`, `id`, and `lost`, or as a five-entry integer array. APIs include `perf_evsel__new()`, `perf_evsel__delete()`, `perf_evsel__open()`, close variants, mmap and munmap helpers, `perf_evsel__mmap_base()`, `perf_evsel__read()`, selector-wide and CPU/thread-specific enable/disable functions, map accessors, `perf_evsel__attr()`, and `perf_counts_values__scale()`.

## Control Flow

A caller creates an evsel from `perf_event_attr`, opens it over CPU and/or thread maps, optionally mmaps it, enables it if disabled, reads counts into `perf_counts_values`, then disables, unmaps, closes, and deletes it. Scaling is a post-read step when time-enabled/time-running indicate multiplexing.

## Dependencies

The header depends on `perf/core.h`, Linux integer types, `stdint.h`, and `stdbool.h`, and forward-declares event attributes and libperf map structures.

## Integration Points

`test-evsel.c` validates standalone evsel behavior for CPU counters, thread counters, disabled/enabled counters, user-space counter reads through mmap metadata, and read-format combinations. `test-evlist.c` uses evsels as members of event lists and manually sets leaders for group read tests.

## Risks

Read-format handling must match the requested kernel format or fields can be left stale. CPU and thread indexes are map indexes, not raw IDs. Scaling decisions must distinguish non-running, non-scaled, and scaled cases without corrupting raw counts.

## Test and Build Signals

The strongest signals are `test_stat_cpu`, `test_stat_thread`, `test_stat_thread_enable`, `test_stat_user_read`, and `test_stat_read_format` in `test-evsel.c`. Successful builds confirm the public API matches internal evsel definitions and Linux `perf_event_attr` expectations.
