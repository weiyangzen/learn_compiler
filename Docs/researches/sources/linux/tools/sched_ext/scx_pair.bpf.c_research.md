# Research: sources/linux/tools/sched_ext/scx_pair.bpf.c

## Purpose
This BPF scheduler demonstrates core-scheduling behavior by pairing CPUs and ensuring each pair runs tasks from the same CPU cgroup at a time. It is a minimal example focused on synchronization and preemption handling.

## Important APIs/Data Structures
Userspace-populated rodata arrays `pair_cpu`, `pair_id`, and `in_pair_idx` describe pair topology. `struct pair_ctx` tracks current cgroup, start time, draining state, active CPUs, and preempted CPUs under a spin lock. Maps include `pair_ctx`, `top_q`, `cgrp_q_arr`, and `cgrp_q_idx_hash`. Static arrays track queue lengths and cgroup queue-index allocation.

## Control Flow
`pair_enqueue()` maps a task to its cgroup queue and pushes the cgroup onto `top_q` when transitioning from empty. `pair_dispatch()` retries `try_dispatch()`, which expires/drains cgroups, waits for paired CPUs, selects a next cgroup, claims a task, and inserts it into the global DSQ. `pair_cpu_release()` marks preemption and kicks the partner with wait; `pair_cpu_acquire()` clears preemption and kicks the partner. Cgroup init/exit allocate and free queue indices.

## Dependencies
It depends on cgroup kfuncs, task PID lookup, BPF queue and array-of-maps support, spin locks, sched_ext CPU acquire/release callbacks, and userspace initialization of inner queue maps.

## Integration Points
`scx_pair.c` computes pair topology, resizes arrays, sets map sizes, initializes `cgrp_q_arr`, and reads counters from BSS. `scx_pair.h` provides queue and cgroup limits.

## Risks
The implementation deliberately works around BPF limitations with opportunistic queueing and fixed maximums. Lost PIDs cause retries. Incorrect stride/topology or inner-map initialization failures prevent correct scheduling.

## Test/Build Signals
Runtime counters report total, dispatched, missing, kicks, preemptions, expirations, and cgroup queue behavior. Pair topology is printed by userspace before attach.
