# Research: sources/linux/tools/perf/util/bpf_skel/bpf_prog_profiler.bpf.c

## Purpose
Profiles another BPF program by attaching fentry/fexit probes and measuring perf event deltas during target program execution.

## Important APIs/data structures
- `events` perf-event-array contains per-CPU perf event fds.
- `fentry_readings` stores values captured at entry.
- `accum_readings` accumulates deltas at exit.
- `num_cpu` controls event-map indexing.

## Control flow
The fentry program records current perf values for the executing CPU. The fexit program reads current values again, subtracts entry readings, and atomically accumulates counter/enabled/running deltas into `accum_readings`.

## Dependencies
Requires userspace to set attach targets to the target BPF program/function and install perf event fds.

## Integration points
`bpf_counter.c` opens one skeleton per target program id, sets attach targets using BTF function names, and reads `accum_readings` into perf counts.

## Risks
Target programs need BTF and attachable fentry/fexit support. Nested/reentrant execution on the same CPU can overwrite a single entry snapshot. Map sizes must match CPU count.

## Test/build signals
Load/attach failures indicate missing BTF or unsupported attach type. Correctness tests compare accumulated deltas for a known target BPF program.
