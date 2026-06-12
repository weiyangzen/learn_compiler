# Research: sources/linux/include/linux/numa_memblks.h

## Purpose
`numa_memblks.h` declares architecture-independent NUMA memory block bookkeeping used during early memory discovery. It tracks physical memory ranges and their node IDs before full memory-management structures are available.

## Important APIs/Data Structures
- `struct numa_memblk` stores a start address, end address, and node ID.
- `struct numa_meminfo` stores a count and an array of memory blocks sized by `NR_NODE_MEMBLKS`.
- `numa_meminfo` is the global memory-block table.
- Helpers include `numa_add_memblk()`, `numa_remove_memblk_from()`, `numa_cleanup_meminfo()`, `numa_reset_distance()`, `numa_set_distance()`, `numa_free_distance()`, `numa_memblks_init()`, and `numa_fill_memblks()`.

## Control Flow
Early architecture code adds detected memory ranges with node IDs, optionally removes or adjusts ranges, cleans up overlaps and invalid entries, and initializes NUMA distance data. Later initialization can fill or consume the memory block table to allocate per-node data and expose topology.

## Dependencies
The header depends on physical address types and NUMA constants from surrounding kernel headers. It is closely tied to memblock-style early boot memory discovery and to generic NUMA initialization in `numa.h`.

## Integration Points
Architecture NUMA parsers feed this table from firmware sources such as ACPI SRAT or device-tree topology. Generic memory initialization consumes it to decide which physical ranges belong to which node and to establish distance matrices.

## Risks
Incorrect overlap cleanup or invalid node assignment can misplace memory into the wrong NUMA node. Early-boot lifetime is important: callers must not rely on data discarded by init annotations unless the configuration keeps memory info. Distance setup must be consistent with available nodes.

## Test/Build Signals
Boot logs should show expected memory-to-node ranges and distance tables. Tests should cover overlapping ranges, holes, invalid nodes, memoryless nodes, and hotplug-related address-to-node queries after initialization.
