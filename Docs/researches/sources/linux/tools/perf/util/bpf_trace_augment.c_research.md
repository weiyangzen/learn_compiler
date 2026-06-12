# Research: sources/linux/tools/perf/util/bpf_trace_augment.c

## Purpose
Connects perf trace's augmented raw syscall BPF skeleton to perf's evlist and exposes maps/programs used for syscall argument augmentation.

## Important APIs/data structures
- Global `augmented_raw_syscalls_bpf *skel` and `struct evsel *bpf_output`.
- APIs include prepare, bpf-output event creation/setup, pid filter setup, map fd retrieval, program lookup, and cleanup.

## Control flow
Prepare opens the skeleton, disables autoattach for all programs except raw `sys_enter`/`sys_exit`, loads, and attaches. A separate helper creates a no-inherit `bpf-output` event, and setup writes each CPU's event fd into the BPF perf-event-array map. Other helpers update PID filters and return syscall/beauty map fds or BPF program handles for tail-call wiring.

## Dependencies
Uses libbpf, perf evlist/evsel, xyarray fd storage, and generated `augmented_raw_syscalls.skel.h`.

## Integration points
Used by perf trace to augment syscall samples and coordinate syscall-specific BPF programs with userspace beautifier maps.

## Risks
Autoattach filtering must keep dispatcher programs attached while leaving augmentation programs callable explicitly. CPU indexing uses perf event fd arrays and must match the BPF map keying. Missing skeleton state makes helper calls no-op or fail.

## Test/build signals
Prepare reports libbpf load errors with text. Event creation failure, negative map fds, and missing program titles are direct diagnostics.
