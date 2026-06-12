# Research: sources/linux/tools/sched_ext/scx_qmap.bpf.c

## Purpose
This BPF scheduler is a five-level FIFO sched_ext example and stress tool. It demonstrates BPF-side PID queues, task storage, core-sched ordering, direct dispatch, high-priority DSQ movement, CPU performance hints, cgroup callbacks, CPU hotplug callbacks, timers, and sub-scheduler dispatch.

## Important APIs/Data Structures
It defines five queue maps plus `queue_arr`, DSQs `SHARED_DSQ`, `HIGHPRI_DSQ`, and `LOWPRI_DSQ`, `task_ctx_stor`, `cpu_ctx_stor`, monitor and low-priority timers, sequence arrays for core scheduling, and many BSS counters. `struct task_ctx` tracks local dispatch, high priority, and core-sched sequence; `struct cpu_ctx` tracks dispatch cursor and cpuperf target.

## Control Flow
`qmap_select_cpu()` tries direct idle CPU dispatch. `qmap_enqueue()` handles test stalls/errors, direct dispatch, low-priority reenq, reenqueue, and FIFO insertion by weight. `qmap_dispatch()` first expedites high-priority tasks, drains shared DSQ, pops weighted FIFO batches, kicks home CPUs for affinity mismatches, and finally tries sub-schedulers. Timers monitor cpuperf/events and periodically reenqueue low-priority tasks. Init creates DSQs and starts timers.

## Dependencies
It depends on sched_ext DSQ iterators, task storage, queue maps, BPF timers, cpuperf kfuncs, cgroup/sub-scheduler callbacks, hotplug callbacks, and compatibility helpers for evolving APIs.

## Integration Points
`scx_qmap.c` sets rodata knobs and struct_ops flags. Userspace reads BSS counters and optional cpuperf metrics. UEI connects exit reporting.

## Risks
Many options intentionally trigger stalls, errors, or infinite dispatch loops. Queue maps cannot remove dequeued tasks, so stale PIDs are expected. Debug dump destructively drains and restores queues, racing with enqueue.

## Test/Build Signals
Counters for enqueue, dispatch, reenqueue, dequeue, core execution, direct dispatch, and expedited paths are printed by userspace. Trace pipe output appears when print options are enabled.
