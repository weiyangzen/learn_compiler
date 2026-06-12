# Research: sources/linux/tools/perf/util/tool_pmu.c

## Purpose
Implements the synthetic 'tool' PMU events such as duration_time, user_time, system_time, topology counts, SMT state, TSC frequency, and target CPU indicators.

## Important APIs/Data Structures
- Primary symbols visible in this file: tool_pmu_event, io, perf_cpu_map, perf_thread_map, perf_cpu, evsel, perf_counts_values, perf_pmu, tool_pmu__skip_event(), tool_pmu__num_skip_events(), tool_pmu__str_to_event(), perf_pmu__is_tool(), evsel__is_tool(), evsel__tool_event(), tool_pmu__event_to_str(), read_until_char(), read_stat_field(), read_pid_stat_field().
- The file's public surface should be interpreted together with the companion header or implementation in this same work item when one exists.

## Control Flow
Event names map to enum values, open prepares timing state or procfs/stat FDs, read computes counts or deltas, and tool_pmu__new creates a perf_pmu with common event metadata.

## Dependencies
- Direct includes observed in the file: "cgroup.h", "counts.h", "cputopo.h", "evsel.h", "pmu.h", "print-events.h", "smt.h", "stat.h", "time-utils.h", "tool_pmu.h", "tsc.h", <api/fs/fs.h>, <api/io.h>, <internal/threadmap.h>, <perf/threadmap.h>, <fcntl.h>.
- The report intentionally treats those include names as dependency signals only; it does not rely on unlisted source files for behavioral claims.

## Integration Points
Used by perf stat and PMU enumeration code to present software-derived metrics through the same evsel/counts pipeline as hardware PMUs.

## Risks
Procfs parsing is field-position sensitive, CPU/thread aggregation is intentionally asymmetric for some events, and architecture gates hide slots/TSC events.

## Test/Build Signals
- Run perf stat tool events on system-wide, per-process, cgroup, per-CPU, x86, arm64, and unsupported-architecture configurations.
- Review build matrix coverage because this file contains preprocessor-gated paths.
