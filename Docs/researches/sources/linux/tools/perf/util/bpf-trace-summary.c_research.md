# Research: sources/linux/tools/perf/util/bpf-trace-summary.c

## Purpose
Implements BPF-backed syscall trace summaries for perf trace. It loads a syscall summary skeleton, controls collection, reads aggregated syscall statistics from BPF maps, and prints summaries by thread, total CPU/global view, or cgroup.

## Important APIs/Data Structures
Public APIs are `trace_prepare_bpf_summary()`, `trace_start_bpf_summary()`, `trace_end_bpf_summary()`, `trace_print_bpf_summary()`, and `trace_cleanup_bpf_summary()`. `struct syscall_data` groups syscall nodes by tid, syscall number, or cgroup id depending on aggregation mode. `struct syscall_node` pairs syscall numbers with `struct syscall_stats` from the BPF skeleton ABI.

## Control Flow
Preparation opens the skeleton, sets rodata aggregation mode, detects cgroup v2, loads and attaches programs, and optionally reads all cgroups. Start/end toggle `skel->bss->enabled`. Printing iterates `syscall_stats_map`, folds entries into a hashmap using mode-specific update functions, copies hashmap values into an array, sorts by total time, and prints formatted tables. Cleanup releases cached cgroups and destroys the skeleton.

## Dependencies
It depends on the generated `syscall_summary` BPF skeleton, BPF map APIs, syscall table lookup, cgroup utilities, perf hashmap utilities, math for standard deviation, and Linux time constants.

## Integration Points
Perf trace can call prepare/start/end around tracing and call print at the end to summarize collected syscall latency/error data. Cgroup mode maps cgroup ids back to names through the cgroup tree read during preparation.

## Risks
Several update calls ignore allocation errors while iterating the BPF map, so summaries can be partial under memory pressure. `print_total_stats()` calls `print_common_stats()` per one-node data item with the global `max_summary`, which works because each total item has one node but is easy to misread. The relative standard deviation divides by average, so zero average would be problematic, though nonzero count/total timing is expected.

## Test/Build Signals
Build requires the syscall summary skeleton and libbpf map APIs. Runtime signals include successful skeleton load/attach, nonzero map entries after enabled tracing, correctly sorted output in all three aggregation modes, and cgroup names appearing when cgroup data is available.
