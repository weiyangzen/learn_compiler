# Research: sources/linux/tools/perf/util/mem2node.h

## Purpose
`mem2node.h` declares the small NUMA lookup structure that maps physical addresses to memory node IDs using an rb-tree of physical ranges.

## Important APIs/Data Structures
- `struct mem2node` stores an rb-tree root, backing `phys_entry` array, and a `cnt` field.
- `mem2node__init()` initializes the map from a `perf_env`.
- `mem2node__exit()` releases allocated storage.
- `mem2node__node()` resolves a physical address to a node number.

## Control Flow
The header defines the API shape only. Callers allocate `struct mem2node`, initialize it from recorded environment memory topology, query addresses, and finally call exit to release the backing entries.

## Dependencies
- Uses Linux rb-tree and type headers.
- Forward-declares `struct perf_env` and `struct phys_entry`.

## Integration Points
- Consumed by memory analysis code that needs NUMA labels for physical sample addresses.
- The implementation in `mem2node.c` builds entries from `perf_env->memory_nodes` and `memory_bsize`.

## Risks
- The exposed `cnt` field is not maintained by the current implementation, so consumers should not rely on it without auditing.
- Querying before successful initialization yields undefined lookup contents unless the caller zeroes the object.

## Test/Build Signals
- Header compile tests should cover stack-allocated `struct mem2node` objects.
- Functional tests should initialize, query, and exit maps for representative NUMA topologies.
