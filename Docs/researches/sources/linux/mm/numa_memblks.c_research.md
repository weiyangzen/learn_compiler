# Research: sources/linux/mm/numa_memblks.c

## Purpose

`sources/linux/mm/numa_memblks.c` manages early NUMA memory block descriptions. It accepts firmware or architecture-provided node memory ranges, sanitizes and merges them, assigns memblock regions to NUMA nodes, preserves reserved-range node information for later hotplug lookups, and maintains the early NUMA distance table.

## Important APIs and Data Structures

- `nodemask_t numa_nodes_parsed`: early node mask populated by architecture NUMA parsers.
- `static struct numa_meminfo numa_meminfo`: primary parsed memory ranges.
- `static struct numa_meminfo numa_reserved_meminfo`: reserved or non-RAM ranges with node attribution.
- `int numa_distance_cnt` and `static u8 *numa_distance`: early node-distance matrix.
- `numa_reset_distance()`, `numa_set_distance()`, `__node_distance()`: allocate, populate, reset, and query the distance table.
- `numa_add_memblk()` and `numa_add_reserved_memblk()`: append ranges to primary or reserved meminfo.
- `numa_cleanup_meminfo()`: trim, move, merge, validate, and clear memblock entries.
- `numa_memblks_init(int (*init_func)(void), bool memblock_force_top_down)`: top-level generic NUMA memblock initialization.
- `numa_fill_memblks(u64 start, u64 end)`: extends existing memblocks to cover gaps in an address interval.
- `phys_to_target_node()` and `memory_add_physaddr_to_nid()` under `CONFIG_NUMA_KEEP_MEMINFO`: physical-address node lookup exports.

## Control Flow

Initialization starts in `numa_memblks_init()`. It clears parsed, possible, and online node masks; resets `numa_meminfo`; marks all memblock memory and reserved ranges as `NUMA_NO_NODE`; clears hotplug flags; resets distances; and calls the architecture-supplied `init_func()`. After optional memblock direction restoration, it calls `numa_cleanup_meminfo()`, gives `numa_emulation()` a chance to replace the topology, and finally registers the cleaned map with `numa_register_meminfo()`.

`numa_cleanup_meminfo()` first trims ranges to actual DRAM limits. Ranges that do not overlap `memblock.memory` move to `numa_reserved_meminfo`; portions above `memblock_end_of_DRAM()` are preserved as reserved; empty ranges are removed. It then detects overlaps. Overlap across different nids is fatal, overlap on the same nid is warned and merged. Adjacent or overlapping same-node ranges are merged if the combined range does not cross another node's memory.

`numa_register_meminfo()` derives `node_possible_map`, writes nids into `memblock.memory`, clears hotplug on nodes containing kernel reserved memory, and checks that page-section granularity can represent the node layout when node ids are not stored in page flags. Distance-table allocation is lazy: the first `numa_set_distance()` call sizes the matrix to the highest known node from parsed masks and meminfo, fills default local/remote values, then stores explicit distances.

## Dependencies

This file depends on memblock memory and reserved region APIs, NUMA nodemask macros, architecture NUMA hooks from `asm/numa.h`, `node_map_pfn_alignment()`, memory hotplug flags, and `sort()`. It calls `numa_emulation()` to support fake NUMA and exports node-distance lookup for other kernel subsystems.

## Integration Points

Architecture NUMA parsers call `numa_add_memblk()`, `numa_add_reserved_memblk()`, and `numa_set_distance()` while building the early topology. `numa_memblks_init()` is the generic bridge from parser output to memblock node assignment. `__node_distance()` backs `node_distance()` users after boot. With `CONFIG_NUMA_KEEP_MEMINFO`, memory hotplug and target-node selection call `memory_add_physaddr_to_nid()` and `phys_to_target_node()` to map physical addresses back to the parsed or reserved meminfo.

## Risks

Range arithmetic and overlap handling are high-risk because all later NUMA placement depends on this sanitized map. Invalid nid values, excessive `NR_NODE_MEMBLKS`, or different-node overlaps can reject NUMA setup. Same-node merges intentionally allow holes only when no other node occupies the combined span, so changes there can corrupt node attribution. Distance allocation uses memblock and marks allocation failure with a sentinel pointer, so callers must keep respecting `numa_distance_cnt`. Hotplug clearing is conservative: any node containing kernel reserved memory becomes hot-unpluggable.

## Test and Build Signals

Boot logs should show range merge messages, overlap warnings or errors, distance-table initialization debug, and node-alignment rejection warnings when applicable. Good tests include firmware NUMA maps with reserved ranges, overlapping same-node ranges, invalid cross-node overlaps, memory hotplug lookups, `CONFIG_NUMA_KEEP_MEMINFO`, `NODE_NOT_IN_PAGE_FLAGS`, and fake NUMA command lines that exercise the `numa_emulation()` integration.
