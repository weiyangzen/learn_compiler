# Research: sources/linux/arch/s390/kernel/numa.c

## Purpose
Provides the minimal s390 NUMA bootstrap, currently establishing a single-node topology over all DRAM.

## Important APIs/Data Structures
- `numa_setup()`: the single exported init helper.
- Uses `node_possible_map`, `NODE_DATA(nid)`, and `pg_data_t`.

## Control Flow
- Clears the possible-node map, marks node 0 possible and online, allocates a `pg_data_t` for every possible node ID from memblock, and initializes node 0 to span all DRAM.
- Sets `NODE_DATA(0)->node_id` and `node_spanned_pages`; other allocated node descriptors remain mostly placeholder structures.

## Dependencies
- Depends on generic NUMA/node APIs, memblock early allocation, and `asm/numa.h`.

## Integration Points
- Called during memory-topology setup so later MM code sees a valid node map and `pg_data_t` array.
- The implementation currently models s390 as a flat single-node machine in this subset.

## Risks
- Minimal current policy means no real NUMA differentiation; if future hardware/topology support expands, this file will need major changes.
- It allocates `pg_data_t` for all `MAX_NUMNODES` early, which is simple but intentionally coarse.

## Test/Build Signals
- Runtime validation comes from successful early memory initialization and sane node maps.
- There are no file-local tests.
