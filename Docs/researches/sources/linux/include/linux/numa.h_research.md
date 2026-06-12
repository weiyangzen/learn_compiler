# Research: sources/linux/include/linux/numa.h

## Purpose
`numa.h` declares generic NUMA helpers and configuration-dependent stubs for node data allocation, node validity, nearest-node lookup, and physical-address-to-node mapping. It sits above the nodemask API and below architecture memory topology code.

## Important APIs/Data Structures
- `NUMA_NO_MEMBLK` is the sentinel for missing NUMA memory blocks.
- `numa_valid_node()` checks whether a node ID is within `[0, MAX_NUMNODES)`.
- `NODE_DATA(nid)` indexes `node_data[]` when `CONFIG_NUMA` is enabled.
- `alloc_node_data()`, `alloc_offline_node_data()`, `numa_nearest_node()`, `nearest_node_nodemask()`, `memory_add_physaddr_to_nid()`, `phys_to_target_node()`, and `numa_fill_memblks()` are generic NUMA hooks.
- `numa_map_to_online_node(node)` maps a node to an online node using `N_ONLINE`.

## Control Flow
On NUMA builds, architecture and generic memory initialization allocate per-node data and map memory ranges to node IDs. Nearest-node helpers search node states or supplied masks. On non-NUMA builds, the same APIs collapse to stubs that return node zero or `NUMA_NO_NODE` depending on the call's meaning.

## Dependencies
The header depends on initialization annotations, basic types, `linux/nodemask.h`, and `asm/sparsemem.h` for NUMA builds. Optional `CONFIG_NUMA_KEEP_MEMINFO` controls whether memory information persists after init.

## Integration Points
Memory hotplug, sparsemem, page allocator setup, node sysfs, and device locality code integrate through these helpers. Architecture code can override `memory_add_physaddr_to_nid()` and `phys_to_target_node()` by defining them before this header's fallback declarations.

## Risks
Non-NUMA stubs can hide code paths that assume meaningful node distances or memory-node mappings. Firmware-provided node IDs must be validated with `numa_valid_node()`. Keeping memory info only during init affects later hotplug or diagnostics unless `CONFIG_NUMA_KEEP_MEMINFO` is enabled.

## Test/Build Signals
Build both NUMA and non-NUMA configurations. Runtime signals include correct `NODE_DATA()` allocation, memory hotplug node assignment, nearest online node selection, and stable behavior when firmware reports offline or invalid nodes.
