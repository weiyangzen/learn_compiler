# Research: sources/linux/tools/lib/perf/tests/test-cpumap.c

## Purpose

`test-cpumap.c` validates basic libperf CPU-map creation, reference counting, and online-CPU iteration.

## Important APIs and Data Structures

The test uses `struct perf_cpu_map`, `struct perf_cpu`, `perf_cpu_map__new_any_cpu()`, `perf_cpu_map__new_online_cpus()`, `perf_cpu_map__get()`, `perf_cpu_map__put()`, and `perf_cpu_map__for_each_cpu()`. It also defines a local `libperf_print()` callback that forwards messages to stderr.

## Control Flow

`test_cpumap()` initializes the test harness, registers the print callback with `libperf_init()`, creates an any-CPU map, increments and decrements its reference count, creates an online-CPU map, iterates every CPU entry, verifies none use the dummy `-1` CPU value, releases the map, and returns success if no test failures were recorded.

## Dependencies

The file depends on libperf cpumap headers, internal test macros, stdio/stdarg for logging, and local test prototypes.

## Integration Points

The test is invoked by `main.c`. It provides map coverage used indirectly by evsel and evlist tests, which rely on CPU maps for system-wide opens and affinity-driven tracepoint capture.

## Risks

The online CPU test assumes entries from `perf_cpu_map__new_online_cpus()` are concrete CPUs, not dummy entries. On constrained systems, permissions or unusual CPU topology could affect map creation.

## Test and Build Signals

Successful execution means any-CPU maps survive get/put balancing and online maps enumerate non-dummy CPUs. Build success confirms the public cpumap API and test macros are available to libperf tests.
