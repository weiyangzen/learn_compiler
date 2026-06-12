# Research: sources/linux/lib/group_cpus.c

## Purpose

This file groups possible CPUs into a requested number of affinity masks while preserving NUMA, cluster, and sibling locality where possible. It is used by kernel subsystems that need to spread work or interrupts evenly across CPUs.

## Important APIs/Data Structures

- `group_cpus_evenly(unsigned int numgrps, unsigned int *nummasks)` is the exported API and returns an allocated array of `struct cpumask`.
- `struct node_groups` stores a node or cluster ID and either CPU count or assigned group count.
- Helper masks map NUMA nodes to CPUs, isolate present versus non-present possible CPUs, and hold temporary node/cluster CPU sets.
- SMP-only helpers include `alloc_groups_to_nodes()`, `alloc_nodes_groups()`, `assign_cpus_to_groups()`, `alloc_cluster_groups()`, and `__try_group_cluster_cpus()`.

## Control Flow

On SMP builds, the public API validates `numgrps`, allocates temporary masks and a result mask array, snapshots `cpu_present_mask`, and builds node-to-CPU masks from possible CPUs. It first groups present CPUs, then groups remaining possible-but-not-present CPUs starting at the next group. The internal grouping path finds active NUMA nodes in the mask. If groups are no more numerous than nodes, it spreads node masks directly across groups. Otherwise it assigns each active node a proportional number of groups, tries to split node CPUs by topology cluster, and falls back to sibling-aware spreading within each node. On non-SMP builds, it allocates the requested array but assigns all possible CPUs to the first mask and reports one initialized mask.

## Dependencies

- Depends on cpumask, NUMA node, CPU topology, sorting, allocation, and CPU hotplug-visible masks from `<linux/cpu.h>`, `<linux/sort.h>`, and related kernel headers.
- Uses `topology_sibling_cpumask()` and `topology_cluster_cpumask()` to improve locality.
- Uses `data_race(cpu_present_mask)` to snapshot present CPUs without taking the CPU hotplug lock.

## Integration Points

- Exported as `group_cpus_evenly` for IRQ affinity and other CPU distribution users.
- Callers own the returned mask array and must free it with the appropriate allocator.
- The result may initialize fewer masks than requested; `*nummasks` communicates the actual number of meaningful groups.

## Risks

- Memory allocation failures at any temporary stage return NULL.
- CPU hotplug can race with the present-mask snapshot, but the code intentionally tolerates this because possible CPUs are covered in the second stage.
- Group counts may be less than requested when active CPU count is smaller than `numgrps`.
- Cluster grouping is skipped if cluster topology is unavailable or would force cross-cluster groups; fallback behavior remains correct but less locality-aware.
- Many invariants are enforced with `WARN_ON_ONCE`, so unexpected topology/count combinations may only warn and continue.

## Test/Build Signals

- Build behavior differs significantly under `CONFIG_SMP`.
- Runtime signals include non-NULL result, `*nummasks`, no duplicate CPU assignment across masks, and full coverage of `cpu_possible_mask`.
- Locality behavior can be checked by inspecting masks on NUMA, clustered, SMT, and UP configurations.
