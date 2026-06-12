# Research: sources/linux/tools/bpf/bpftool/skeleton/profiler.bpf.c

## Purpose
`profiler.bpf.c` is the BPF side of `bpftool prog profile`. It samples selected perf events at function entry and exit for a target BPF program and accumulates per-CPU deltas.

## Important APIs/Data Structures
It defines a local `bpf_perf_event_value` layout and four maps: `events` perf event array, `fentry_readings`, `accum_readings`, and `counts`. Volatile rodata values `num_cpu` and `num_metric` configure map indexing, with `MAX_NUM_METRICS` limiting metrics to four.

## Control Flow
The `fentry/XXX` program looks up per-metric storage and reads perf counters before target execution. The `fexit/XXX` program reads counters after execution, increments a per-CPU sample count, computes deltas through `fexit_update_maps()`, and accumulates counter/enabled/running values.

## Dependencies
The file depends on `vmlinux.h`, BPF helper/tracing headers, perf event array map support, fentry/fexit attachment support, and userspace skeleton code that rewrites or attaches the placeholder target sections.

## Integration Points
`prog.c` includes `profiler.skel.h`, opens perf events, populates the `events` map, attaches the skeleton to a target program, and reads accumulated maps for output.

## Risks
The fixed maximum metric count must match userspace parsing. Counter reads can fail and then skip samples. Per-CPU aggregation semantics require userspace to sum across CPUs correctly and account for enabled/running scaling.

## Test/Build Signals
Skeleton generation is required for bpftool profile. Runtime tests need fentry/fexit support on BPF programs and hardware/software perf events available for selected metrics.
