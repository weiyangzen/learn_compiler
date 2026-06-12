# Research: sources/linux/tools/perf/util/bpf_skel/syscall_summary.bpf.c

## Purpose
Collects syscall count, error count, and latency statistics in BPF, aggregated by thread, CPU, or cgroup.

## Important APIs/data structures
- `syscall_trace_map` stores syscall number and entry timestamp by tid.
- `syscall_stats_map` stores `struct syscall_stats` by `struct syscall_key`.
- Volatile rodata `aggr_mode` and `use_cgroup_v2` select aggregation behavior.
- Programs: `sys_enter`, `sys_exit`, and `process_exit`.

## Control flow
On syscall enter, the program records syscall number and timestamp for the current tid. On exit or process exit, it finds the entry record, selects the aggregation key, computes duration, updates count/error/total/squared/min/max stats, and deletes the trace entry.

## Dependencies
Uses BTF tracepoints, BPF CO-RE for cgroup v1 access, and shared definitions from `syscall_summary.h`.

## Integration points
Userspace configures aggregation mode, toggles `enabled`, and reads `syscall_stats_map` for summaries.

## Risks
Lost enter records mean exits are ignored. Squared duration can overflow for very long or numerous calls. Cgroup v1/v2 handling depends on kernel layout and helper availability.

## Test/build signals
Validate counts and errors against known syscall workloads and compare aggregation by thread, CPU, and cgroup.
