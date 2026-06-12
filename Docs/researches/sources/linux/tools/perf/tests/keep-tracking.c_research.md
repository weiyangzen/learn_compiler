# Research: sources/linux/tools/perf/tests/keep-tracking.c

## Purpose
This file tests that a dummy software event can keep perf tracking records flowing while another event is disabled. It specifically checks that `PERF_RECORD_COMM` records are captured before and after disabling the non-dummy event.

## Important APIs/data structures
Key objects are `struct record_opts`, `struct perf_thread_map`, `struct perf_cpu_map`, `struct evlist`, `struct evsel`, and perf mmap buffers. Important APIs include `parse_event()`, `evlist__config()`, `evlist__open()`, `evlist__mmap()`, `evlist__enable()`, `evlist__disable()`, `evsel__disable()`, `perf_mmap__read_event()`, and `prctl(PR_SET_NAME)`.

## Control flow
The test creates thread and CPU maps, parses `dummy:u` and `cpu-cycles:u`, enables `comm` tracking on the first evsel, opens and mmaps the evlist, then performs two phases. First it enables all events, changes the process name, disables the list, and searches mmap data for one matching COMM record. Second it re-enables the list, disables the last evsel, changes the name again, disables the list, and verifies the dummy event kept tracking active.

## Dependencies
It depends on perf_event permissions, online CPU maps, thread maps, mmap support, and `prctl()` process naming. Permission or open failures can cause a skip.

## Integration points
The suite is `DEFINE_SUITE("Use a dummy software event to keep tracking", keep_tracking)`. It covers record-session behavior where a dummy event is used to preserve metadata tracking while workload events are disabled.

## Risks
The test expects exactly one matching COMM record per phase; extra duplicate records or delayed records can fail it. It also depends on event order: first event is dummy, last event is cycles.

## Test/build signals
Opening failure for dummy/cycles returns `TEST_SKIP`. Failure to find either generated COMM record indicates tracking metadata was lost or mmap reading missed the record.
