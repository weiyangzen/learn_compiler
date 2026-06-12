# Research: sources/linux/tools/perf/util/bpf_skel/kwork_top.bpf.c

## Purpose
BPF program for live `perf kwork top` runtime aggregation across scheduler tasks, IRQ handlers, and softirqs.

## Important APIs/data structures
- Task storage `kwork_top_task_time` records scheduler start times.
- `kwork_top_irq_time` records IRQ/softirq start times.
- `kwork_top_tasks` stores task metadata by pid/cpu.
- `kwork_top_works` accumulates runtime by work key.
- `kwork_top_cpu_filter` optionally filters CPUs.

## Control flow
Sched switch records runtime for the outgoing task and start time for the incoming task. IRQ and softirq entry/exit pairs store timestamps and accumulate deltas. All paths check `enabled` and optional CPU filters.

## Dependencies
Uses BTF tracepoints, CO-RE task reads, and userspace-rodata timestamps from `bpf_kwork_top.c`.

## Integration points
Userspace enables only selected programs, fills CPU filters, reads work/task maps, and maps work keys back to perf kwork classes.

## Risks
Start-time fallbacks use `from_timestamp` when an entry timestamp is absent, which can overcount partial intervals. Per-CPU hash maps can fill under high work cardinality. Layouts must remain synced with userspace mirrors.

## Test/build signals
Runtime checks should verify scheduler, IRQ, softirq class totals and CPU-filter behavior under known workloads.
