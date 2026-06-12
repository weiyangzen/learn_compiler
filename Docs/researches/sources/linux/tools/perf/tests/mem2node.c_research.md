# Research: sources/linux/tools/perf/tests/mem2node.c

## Purpose
This file tests address-to-NUMA-node lookup through the `mem2node` mapping helper.

## Important APIs/data structures
Important structures are `struct mem2node`, `struct memory_node`, `struct perf_env`, and the local `struct node` test table. Key APIs are `perf_cpu_map__new()`, bitmap allocation and bit setting, `mem2node__init()`, `mem2node__node()`, and `mem2node__exit()`.

## Control flow
`get_bitmap()` parses CPU-like range strings into a bitmap. `test__mem2node()` builds three memory nodes with block size `0x100`, assigns bitmaps for ranges `0`, `1-2`, and `5-7,9`, initializes the mem2node map, checks several addresses resolve to nodes 0, 1, or 3, and checks gaps/out-of-range addresses return `-1`.

## Dependencies
It depends on perf CPU map parsing, Linux bitmap helpers, perf environment memory-node layout, and mem2node implementation.

## Integration points
The suite is `DEFINE_SUITE("mem2node", mem2node)`. It covers the address classification used by memory profiling/reporting.

## Risks
The test reuses CPU-map syntax to construct memory-block bitmaps. Any change in how `memory_bsize`, bitmap indices, or address division is interpreted will affect expected nodes.

## Test/build signals
Passing confirms known addresses map to expected NUMA nodes and holes return `-1`. Allocation or initialization failure triggers assertion failures.
