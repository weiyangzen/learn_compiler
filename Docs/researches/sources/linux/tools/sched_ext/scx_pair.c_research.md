# Research: sources/linux/tools/sched_ext/scx_pair.c

## Purpose
This userspace loader configures CPU pairs for the `scx_pair` BPF scheduler, initializes its cgroup queue map-of-maps, attaches the scheduler, and reports runtime counters.

## Important APIs/Data Structures
It uses `struct scx_pair` skeleton APIs, `RESIZE_ARRAY()` for `pair_cpu`, `pair_id`, and `in_pair_idx`, `bpf_map__set_max_entries()` for `pair_ctx`, `bpf_map_create()` for inner cgroup queues, and `SCX_OPS_*`/`UEI_*` macros.

## Control Flow
`main()` opens the skeleton, sets CPU count and batch duration, parses stride and verbose options, validates positive stride and even CPU count, builds pair rodata arrays, loads the skeleton, initializes every inner queue in `cgrp_q_arr`, attaches struct_ops, prints counters once per second, and restarts on requested UEI restart.

## Dependencies
It depends on libbpf, BPF map syscalls, generated skeletons, `scx_pair.h` constants, and possible CPU count discovery.

## Integration Points
It supplies topology and map initialization required by `scx_pair.bpf.c`. It reads BSS counters such as `nr_total`, `nr_dispatched`, `nr_missing`, `nr_kicks`, and cgroup queue stats.

## Risks
The scheduler requires an even CPU count. Bad stride values can pair a CPU with itself or create three-way conflicts, caught by `SCX_BUG_ON()`. Initializing thousands of inner maps can fail under resource limits.

## Test/Build Signals
Startup prints the computed `Pairs:` list and `Initializing...` progress. Runtime `[SEQ]` blocks expose dispatch, preemption, expiration, and cgroup queue counters.
