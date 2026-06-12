# Research: sources/linux/arch/powerpc/mm/numa.c

## Purpose
- Implements PowerPC NUMA topology discovery, distance modeling, CPU-node mapping, node-data setup, and memory-hotplug node assignment.
- Bridges firmware/device-tree associativity models into Linux NUMA node IDs for both boot-time topology and dynamic updates such as VPHN or DRCONF memory hotplug.

## Important APIs/Data Structures
- Exports `numa_cpu_lookup_table`, `node_to_cpumask_map`, `__node_distance()`, `of_node_to_nid()`, and `update_numa_distance()` for use by scheduler, memory, and device-tree code.
- Key internal helpers include `find_primary_domain_index()`, `parse_numa_properties()`, `numa_setup_cpu()`, `mem_topology_setup()`, `initmem_init()`, and hotplug helpers like `hot_add_scn_to_nid()`.
- Core data structures include the CPU lookup table, per-node cpumask map, form1/form2 distance tables, and `assoc_arrays` for DRCONF lookup-array parsing.

## Control Flow
- Early boot parses the `numa=` kernel parameter, discovers the firmware affinity form, optionally initializes form2 distance tables, and scans present CPUs plus memory nodes to mark nodes online and assign memblocks.
- After topology discovery, `mem_topology_setup()` intersects possible and online nodes, allocates node cpumasks, seeds CPU-node mappings, and later `initmem_init()` allocates `NODE_DATA` and installs CPU hotplug callbacks.
- Runtime paths handle VPHN-assisted CPU-home-node changes, CPU prepare events, and memory-hotplug section-to-node mapping for both DRCONF-backed and static memory nodes.

## Dependencies
- Depends heavily on OF/device-tree properties such as `ibm,associativity`, `ibm,associativity-reference-points`, `ibm,numa-distance-table`, and DRCONF lookup arrays.
- Uses memblock, sparsemem, CPU hotplug, cpusets, firmware feature flags, hypervisor calls (`hcall_vphn`), and PowerPC thread-sibling helpers.

## Integration Points
- Feeds scheduler and memory-policy code through CPU-to-node mappings, `node_to_cpumask_map`, and distance lookups.
- Coordinates with hotplug and partition-mobility features so future CPUs and memory sections land on the correct nodes after topology changes.

## Risks
- This file contains many firmware- and platform-specific fallbacks; malformed associativity properties can silently degrade to non-NUMA behavior or first-online-node defaults.
- Form1/form2 distance parsing is intricate and trusts several external tables to be internally consistent; broken firmware can yield misleading locality data rather than a clean failure.
- The code must keep all SMT siblings of a core on the same node; VPHN or hotplug mismatches here would break scheduler locality assumptions.

## Test/Build Signals
- Boot-time logging is a major signal: the file prints when NUMA is disabled, reports node counts, and can dump CPU topology per node.
- Behavior is gated by `CONFIG_NUMA`, `CONFIG_PPC_SPLPAR`, `CONFIG_MEMORY_HOTPLUG`, firmware features, and device-tree presence.
- There are no local tests; realistic validation comes from correct node online maps, sane `numactl`/distance output, and reliable CPU/memory hotplug on supported firmware.
