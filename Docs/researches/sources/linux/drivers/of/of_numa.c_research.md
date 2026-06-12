# Research: sources/linux/drivers/of/of_numa.c

## Purpose
`of_numa.c` parses NUMA topology information from Device Tree. It records CPU nodes, memory ranges, distance matrices, and per-device NUMA node lookup.

## Important APIs/Data Structures
- `of_numa_init()` is the initialization entry point.
- `of_node_to_nid()` resolves a device node to a NUMA node by walking ancestors.
- Internal parsers: `of_numa_parse_cpu_nodes()`, `of_numa_parse_memory_nodes()`, `of_numa_parse_distance_map_v1()`, `of_numa_parse_distance_map()`.
- External NUMA state touched: `numa_nodes_parsed`, `numa_add_memblk()`, `numa_set_distance()`, `node_possible()`.

## Control Flow
Initialization first scans CPU nodes for `numa-node-id` and sets parsed node bits when valid. It then scans memory nodes, requires a valid `numa-node-id`, converts each address range with `of_address_to_resource()`, adds memory blocks to NUMA state, and records parsed nodes. If memory parsing succeeds, it looks for a node compatible with `numa-distance-map-v1` and parses `distance-matrix` entries in triples of source node, destination node, and distance.

`of_node_to_nid()` starts at the given device node, repeatedly reads `numa-node-id`, and walks to parents only when the property is absent. Invalid property data stops the search and emits a warning. A found NID is returned only if it is within `MAX_NUMNODES` and possible; otherwise `NUMA_NO_NODE` is returned.

## Dependencies
The file depends on OF core lookup/property helpers, OF address translation, nodemask APIs, `numa_memblks`, and architecture NUMA definitions such as `LOCAL_DISTANCE`, `MAX_NUMNODES`, and `NUMA_NO_NODE`.

## Integration Points
Architecture NUMA initialization can call `of_numa_init()` during boot. Device locality code uses `of_node_to_nid()` to assign devices to NUMA nodes. Memory block parsing integrates with generic NUMA memory-range registration.

## Risks
Memory parsing returns the last parser status and treats malformed ranges as fatal. Distance maps must use valid semantics: local distance for same-node pairs and greater-than-local for remote pairs. Only `nodeb > nodea` triggers symmetric default setting, so input ordering matters for complete matrices. Systems booted with `numa=off` or defective DT data can produce parsed NIDs that are not possible and are therefore suppressed.

## Test/Build Signals
There is no direct KUnit suite in this file. Runtime signals include `OF: NUMA` logs, warnings for NIDs beyond `MAX_NUMNODES`, memory-node parse errors, and invalid distance diagnostics. Build coverage depends on architecture NUMA support and OF address support.
