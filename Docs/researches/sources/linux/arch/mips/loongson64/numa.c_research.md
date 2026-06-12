# Research: sources/linux/arch/mips/loongson64/numa.c

## Purpose
- Builds the NUMA topology, node memory layout, distance matrix, and CPU-to-node masks for Loongson64 systems.

## Important APIs/Data Structures
- Exports `__node_distances` and `__node_cpumask` for generic NUMA consumers.
- `prom_meminit()` drives `cpu_node_probe()`, `init_topology_matrix()`, per-node `szmem()` plus `node_mem_init()`, and logical CPU mask assignment that skips reserved firmware CPUs.

## Control Flow
- The code marks nodes possible/online, computes intra-package versus inter-package distances, allocates `NODE_DATA`, reserves kernel and integrated-GPU memory ranges on node 0, then maps active logical CPUs onto nodes.

## Dependencies
- Depends on `loongson_sysconf` topology values and the LEFI memory parsing helper `szmem()` from `init.c`.

## Integration Points
- Feeds the generic NUMA page allocator, zone sizing, PCI NUMA fallback (`pcibus_to_node()` returns node 0), and scheduler topology.

## Risks
- Mismatch between firmware CPU masks and logical CPU numbering can misassign CPUs to nodes; reserved GPU memory assumptions are also bridge-specific.

## Test/Build Signals
- With `CONFIG_NUMA`, boot logs should show discovered nodes, PFN ranges, and CPU-to-node assignments that match hardware topology.
