# Research: sources/linux/samples/bpf/lathist_kern.c

## Purpose
Measures preemption-off latency histograms per CPU using kprobes on `trace_preempt_off` and `trace_preempt_on`.

## Important APIs/Data Structures
Defines `my_map` for per-CPU start timestamps and `my_lat` for per-CPU log2 latency buckets. Helper functions `log2` and `log2l` compute bucket indexes.

## Control Flow
`bpf_prog1` records `bpf_ktime_get_ns()` for the current CPU when preemption is disabled. `bpf_prog2` reads the timestamp when preemption is enabled, computes elapsed time, buckets it, and atomically increments the histogram.

## Dependencies
Depends on kprobe availability for trace preempt functions, BPF maps/helpers, and `MAX_CPU` being sufficient for the machine.

## Integration Points
Loaded by `lathist_user.c`, which reads `my_lat` and prints histograms.

## Risks
Hard-coded `MAX_CPU = 4` ignores larger systems. Missed start events or offline CPUs produce sparse histograms. Kprobe target names may vary with kernel configuration.

## Test/Build Signals
Successful load/attach plus increasing `my_lat` counters while the system runs. Build emits `lathist_kern.o`.
