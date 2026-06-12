# Research: sources/linux/tools/perf/util/bpf_skel/syscall_summary.h

## Purpose
Defines the shared ABI for syscall summary aggregation keys and values.

## Important APIs/data structures
- `enum syscall_aggr_mode` selects thread, CPU, or cgroup aggregation.
- `struct syscall_key` contains cgroup id, CPU-or-TID, and syscall number.
- `struct syscall_stats` contains total time, squared sum, max/min time, count, and error count.

## Control flow
No executable flow; BPF and userspace use these layouts for map keys and values.

## Dependencies
Included by `syscall_summary.bpf.c` and userspace syscall summary readers.

## Integration points
Map decoding and BPF update logic depend on this shared struct layout.

## Risks
Field order and widths are map ABI. Changing them requires coordinated userspace and BPF updates.

## Test/build signals
Runtime map reads should produce sane values for all aggregation modes.
