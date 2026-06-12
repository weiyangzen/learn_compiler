# Research: sources/linux/tools/perf/util/bpf_ftrace.c

## Purpose
Provides BPF support for perf ftrace latency measurement, either around one kernel function or between a pair of raw tracepoints.

## Important APIs/data structures
- Global `struct func_latency_bpf *skel` owns maps and links.
- Main functions are `perf_ftrace__latency_prepare_bpf`, `perf_ftrace__latency_start_bpf`, `perf_ftrace__latency_stop_bpf`, `perf_ftrace__latency_read_bpf`, and cleanup.
- Configures `latency`, `cpu_filter`, and `task_filter` maps, plus BSS stats `count`, `total`, `min`, and `max`.

## Control flow
Prepare validates exactly one function or two events, opens the skeleton, sets histogram parameters, sizes filter maps, loads the program, fills CPU/task filters, then attaches kprobe/kretprobe or raw tracepoint begin/end programs. Start/stop toggles `enabled`. Read sums per-CPU histogram buckets and copies aggregate stats, converting nanoseconds to microseconds when requested.

## Dependencies
Depends on perf ftrace structs, CPU/thread maps, stats, libbpf map APIs, `set_max_rlimit()`, and generated `func_latency.skel.h`.

## Integration points
Called from the ftrace latency command path; returns `/dev/null` as a pollable fd placeholder because the result path is BPF maps rather than perf samples.

## Risks
Only one function or exactly two event names are supported. Nested calls overwrite timestamps in the BPF map. Attach errors leave cleanup to the out path, and unit conversion must match `ftrace->use_nsec`.

## Test/build signals
Skeleton open/load/attach errors are explicit. Runtime validation can compare histogram buckets and stats after toggling start/stop on known functions or tracepoints.
