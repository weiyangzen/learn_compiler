# Research: sources/linux/tools/perf/util/mem2node.c

## Purpose
`mem2node.c` builds a physical-address-to-NUMA-node lookup table from `perf_env` memory node bitmaps. It compresses adjacent blocks for the same node into ranges and stores those ranges in an rb-tree for lookup.

## Important APIs/Data Structures
- Internal `struct phys_entry` stores rb-tree node, start, end, and node ID.
- `mem2node__init()` builds the range array and rb-tree from `env->memory_nodes`.
- `mem2node__exit()` frees the allocated range array.
- `mem2node__node()` returns the NUMA node containing a physical address or `-1`.

## Control Flow
Initialization zeroes the map, counts all set memory bitmap bits to size an entry array, then walks every node bitmap. For each set bit it computes `start = bit * memory_bsize`; if the previous entry is adjacent and belongs to the same node, it extends that entry, otherwise it initializes a new range. The array is optionally shrunk after merging, then each range is inserted into an rb-tree ordered by start address.

Lookup walks the rb-tree by comparing the queried address against each range's start/end and returns the matching node.

## Dependencies
- Uses `env.h` for `struct perf_env` memory topology.
- Uses Linux bitmap, rb-tree, kernel, zalloc, and warning helpers.
- Emits debug range logs through `debug.h`.

## Integration Points
- Used by perf memory analysis to map physical sample addresses to NUMA nodes.
- Complements `mem-info` physical address storage and memory-event/c2c interpretation.

## Risks
- If no memory nodes are available, `j == 0` triggers a warning and can leave `entries` as NULL; callers should tolerate failed or empty topology.
- Ranges are inserted in start order but lookup relies on rb-tree comparisons, so overlapping or unsorted topology from the environment would produce ambiguous results.
- `struct mem2node` has a `cnt` field in the header that this implementation does not populate.

## Test/Build Signals
- Tests should build maps from multi-node bitmaps, verify adjacent range merging, and query boundary addresses.
- Empty topology tests should verify the warning path and `mem2node__node()` returning `-1`.
- NUMA memory sample tests should compare physical addresses against expected nodes.
