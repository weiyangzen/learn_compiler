# Research: sources/linux/tools/lib/perf/tests/test-evlist.c

## Purpose

`test-evlist.c` validates libperf event lists across CPU counting, thread counting, grouped leaders, enable/disable transitions, mmap event capture, and multiplexed counter scaling.

## Important APIs and Data Structures

The file uses `perf_evlist`, `perf_evsel`, CPU/thread maps, `perf_event_attr`, `perf_counts_values`, mmap iteration, and `union perf_event`. Helper tests include `test_stat_cpu()`, `test_stat_thread()`, `test_stat_thread_enable()`, `test_mmap_thread()`, `test_mmap_cpus()`, `display_error()`, and `test_stat_multiplexing()`.

## Control Flow

Each stat test builds maps, creates one or more evsels, adds them to an evlist, sets leaders when grouping is needed, opens the evlist, reads counts, then closes and deletes resources. The mmap thread test configures the `sys_enter_prctl` tracepoint, forks a child, captures 100 generated `prctl()` calls, and drains mmap events. The CPU mmap test pins the current process to each online CPU and expects at least one event per CPU. The multiplexing test compares one non-multiplexed hardware instruction counter against fifteen multiplexed counters after scaling.

## Dependencies

The file depends on Linux perf-event UAPI, scheduling affinity APIs, fork/wait/prctl, sysfs tracepoint ID lookup, libperf cpumap/threadmap/evlist/evsel/mmap/event APIs, and internal evsel/test headers.

## Integration Points

`main.c` invokes `test_evlist()`. The test ties together almost every listed perf API surface, including ring-buffer reads from `mmap.c` and scaling from `evsel.h`.

## Risks

Tracepoint tests require debugfs/tracing event IDs and sufficient perf permissions. Affinity changes must be restored. Multiplexing tolerance assumes scaled counts stay within one percent of the non-multiplexed reference, which can be sensitive to system load and PMU availability.

## Test and Build Signals

Passing signals include nonzero counts for CPU/thread events, zero counts before enabling disabled events, exact 100 child tracepoint records, at least online-CPU-count system-wide records, and multiplexing average error between -1% and +1%.
