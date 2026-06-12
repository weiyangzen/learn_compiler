# Research: sources/linux/tools/sched_ext/scx_cpu0.bpf.c

## Purpose
This BPF scheduler concentrates runnable work on CPU0 through a custom DSQ. It is designed to stress sched_ext bypass behavior and load-balancer recovery when only one CPU is actively draining the queue.

## Important APIs/Data Structures
It defines `nr_cpus`, `DSQ_CPU0`, `stats` as a two-entry percpu array, `stat_inc()`, UEI state, and `cpu0_ops`. Stats index zero tracks local queueing and index one tracks CPU0 queueing.

## Control Flow
`cpu0_select_cpu()` always returns CPU0. `cpu0_enqueue()` queues tasks not currently on CPU0 to their local DSQ, otherwise inserts them into `DSQ_CPU0`. `cpu0_dispatch()` only drains `DSQ_CPU0` when dispatching on CPU0. `cpu0_init()` creates the custom DSQ. `cpu0_exit()` records UEI state.

## Dependencies
It depends on sched_ext DSQ creation/insertion/move kfuncs, BPF percpu arrays, common BPF helpers, and the userspace loader to set `nr_cpus`.

## Integration Points
`scx_cpu0.c` loads this scheduler, reads the `stats` map, and prints aggregate local versus CPU0 queue counts. The sched_ext core invokes the struct_ops callbacks in `cpu0_ops`.

## Risks
The scheduler is intentionally impractical and can create long queues or stalls if bypass behavior is broken. Tasks unable to run on CPU0 must be handled locally, so CPU affinity constraints are central to correctness.

## Test/Build Signals
Successful init creates DSQ zero. Userspace should print increasing `local=` and `cpu0=` counters. Load failure messages come through `scx_bpf_error()` and UEI reporting.
