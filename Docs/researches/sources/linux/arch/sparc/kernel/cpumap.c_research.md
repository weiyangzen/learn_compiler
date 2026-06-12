# Research: sources/linux/arch/sparc/kernel/cpumap.c

## Purpose
Builds a CPU-topology tree and derives a CPU distribution map used to spread work across SPARC64 CPUs with topology-aware heuristics.

## Important APIs/Data Structures
- `struct cpuinfo_node`, `struct cpuinfo_level`, and `struct cpuinfo_tree` represent the CPU hierarchy (root, NUMA node, core, proc/strand).
- `build_cpuinfo_tree()` constructs the topology from per-CPU `cpu_data` and online CPU masks.
- `iterate_cpu()` walks the tree using either `niagara_iterate_method` or `generic_iterate_method`.
- `map_to_cpu()` is the exported API that returns a CPU for an arbitrary index, while `cpu_map_rebuild()` regenerates the mapping.

## Control Flow
When first needed or after topology changes, `_cpu_map_rebuild()` frees any old tree, enumerates online CPUs, builds a hierarchical tree, and precomputes `cpu_distribution_map[]` by repeated topology-aware iteration. `map_to_cpu()` serializes access with a spinlock, lazily rebuilds if necessary, and on hotplug systems retries until it gets an online target. Niagara-class chips use a custom traversal that prefers different cores and proc groups before sibling strands; other chips use a more generic node/core/proc round-robin policy.

## Dependencies
Depends on per-CPU SPARC topology fields (`core_id`, `proc_id`), NUMA helpers, cpumasks, hotplug state, and the public declarations in `cpumap.h`.

## Integration Points
Enabled under `CONFIG_SPARC64_SMP` and exported for other SPARC64 SMP code that wants stable CPU distribution decisions.

## Risks
Topology assumptions are encoded directly in the tree-construction and rover logic. If CPU ordering in `__cpu_data` stops matching the documented sort assumptions, the tree becomes inconsistent. Hotplug races and fallback logic are also subtle.

## Test/Build Signals
Build signal is `cpumap.o` under `CONFIG_SPARC64_SMP`. Runtime signals are balanced CPU selection patterns and successful rebuilds after hotplug changes.
