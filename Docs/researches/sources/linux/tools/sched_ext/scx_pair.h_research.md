# Research: sources/linux/tools/sched_ext/scx_pair.h

## Purpose
This shared header defines fixed limits for the pair scheduler's per-cgroup queues and maximum number of cgroups.

## Important APIs/Data Structures
It defines `MAX_QUEUED` as 4096 and `MAX_CGRPS` as 4096 inside an include guard.

## Control Flow
There is no control flow.

## Dependencies
There are no external includes. Both BPF and userspace files rely on the constants.

## Integration Points
`scx_pair.bpf.c` uses the constants for queue map capacities, array sizes, and cgroup queue index allocation. `scx_pair.c` uses them when creating inner BPF queue maps and iterating initialization.

## Risks
The fixed limits bound scalability. Raising them increases map memory consumption and initialization cost; lowering them can cause cgroup creation failure or queue overflow under load.

## Test/Build Signals
Compile success validates shared constant visibility. Runtime failures appear as BPF errors such as queue overflow or userspace inner-map creation failures.
