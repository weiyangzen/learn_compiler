# Research: sources/linux/arch/mips/kernel/cacheinfo.c

## Purpose
Populates the generic Linux cacheinfo view for MIPS CPUs by translating `cpuinfo_mips` cache descriptors into cache levels, leaves, and shared CPU masks.

## Important APIs/Data Structures
Important functions are `init_cache_level` and `populate_cache_leaves`, assisted by `fill_cpumask_siblings`, `fill_cpumask_cluster`, and the local `populate_cache` macro.

## Control Flow
The code inspects current CPU cache descriptors, counts cache levels and leaves, then fills each `struct cacheinfo` leaf with size/associativity metadata and the CPUs that share that cache level according to sibling or cluster topology.

## Dependencies
Depends on the generic `linux/cacheinfo.h` framework and on MIPS topology helpers such as `cpus_are_siblings`, `cpu_cluster`, and the populated `cpuinfo_mips` cache fields.

## Integration Points
Integrated with sysfs cacheinfo exposure and any generic kernel component that queries cache topology through `struct cpu_cacheinfo` on MIPS.

## Risks
Incorrect level counting or shared-mask assignment produces misleading topology rather than immediate crashes, which can still harm scheduler decisions or observability tools.

## Test/Build Signals
Build signal is linkage with the cacheinfo framework. Runtime confidence comes from sensible cache topology exported in sysfs and matching hardware characteristics on SMP/clustered systems.
