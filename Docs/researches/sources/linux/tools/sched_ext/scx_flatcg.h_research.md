# Research: sources/linux/tools/sched_ext/scx_flatcg.h

## Purpose
This shared header defines constants and data layouts used by both the flatcg BPF scheduler and its userspace loader.

## Important APIs/Data Structures
`FCG_HWEIGHT_ONE` defines the fixed-point unit for hierarchical weights. `enum fcg_stat_idx` enumerates all statistic counters, ending in `FCG_NR_STATS`. `struct fcg_cgrp_ctx` stores per-cgroup active/runnable counts, queue state, configured and effective weights, child weight sum, generation, virtual-time delta, and task virtual-time cursor.

## Control Flow
There is no control flow. The enum drives stats map indexing and userspace output grouping; the struct is used as BPF cgroup storage.

## Dependencies
It depends on fixed-width integer types being available from the including environment. In BPF this comes through `common.bpf.h`; in userspace through `common.h`.

## Integration Points
`scx_flatcg.bpf.c` uses the enum and struct directly for stats and cgroup storage. `scx_flatcg.c` uses the enum to read and print the percpu stats map.

## Risks
Changing enum order breaks userspace interpretation of existing BPF stats. Changing `struct fcg_cgrp_ctx` affects BPF storage layout and all cgroup scheduling calculations.

## Test/Build Signals
Compilation of both flatcg source files validates the shared definitions. Runtime stat output alignment is the practical signal that enum order remains consistent.
