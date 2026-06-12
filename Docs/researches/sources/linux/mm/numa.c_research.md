# Research: sources/linux/mm/numa.c

## Purpose

`sources/linux/mm/numa.c` provides the generic early NUMA node-data allocation path and fallback helpers for builds that do not supply architecture-specific physical-address-to-node mapping. It owns the global `node_data[MAX_NUMNODES]` pointer array used by `NODE_DATA(nid)` and allocates `pg_data_t` structures from memblock during boot.

## Important APIs and Data Structures

- `struct pglist_data *node_data[MAX_NUMNODES]`: exported per-node memory management metadata pointer table.
- `alloc_node_data(int nid)`: allocates and zeroes one `pg_data_t` for an online or parsed node using node-local memblock allocation where possible.
- `alloc_offline_node_data(int nid)`: allocates a `pg_data_t` for an offline node with `memblock_alloc_or_panic()`.
- `memory_add_physaddr_to_nid(u64 start)`: weak-style fallback behind `#ifndef`; returns node 0 for memory hotplug if no better implementation is provided.
- `phys_to_target_node(u64 start)`: fallback for choosing a target node for a physical address; also returns node 0.

## Control Flow

`alloc_node_data()` rounds `sizeof(pg_data_t)` to cacheline alignment, asks memblock for local memory via `memblock_phys_alloc_try_nid()`, panics on failure, logs the allocated range, checks the actual backing node with `early_pfn_to_nid()`, stores the virtual address in `node_data[nid]`, and clears the structure. `alloc_offline_node_data()` is a simpler allocation path for nodes that need metadata before they are online. The two fallback mapping helpers are passive stubs that warn once and default to node 0.

## Dependencies

This file depends on early-boot memblock allocation, `PAGE_SHIFT`/`__va()` physical-to-virtual conversion, `pg_data_t` layout from the memory manager, and NUMA helper macros from `linux/numa.h` and `linux/numa_memblks.h`. The fallback helpers are compiled only when an architecture or NUMA memblock implementation has not already provided macros or definitions.

## Integration Points

`node_data` is consumed broadly by zone, page allocator, reclaim, and memory hotplug code through `NODE_DATA()`. `alloc_node_data()` is called during architecture NUMA initialization after node ranges are known. `memory_add_physaddr_to_nid()` and `phys_to_target_node()` are exported GPL symbols used by memory hotplug and physical-address placement logic; stronger implementations are supplied by files such as `numa_memblks.c` when `CONFIG_NUMA_KEEP_MEMINFO` is enabled.

## Risks

The main risk is boot-time allocation failure: `alloc_node_data()` panics because the kernel cannot run without node metadata. The fallback address-to-node helpers deliberately degrade to node 0, which is functional but can lead to poor placement or misleading hotplug behavior on systems without an architecture-specific implementation. A wrong `early_pfn_to_nid()` result is only logged, not treated as fatal.

## Test and Build Signals

Build coverage comes from NUMA-enabled kernel configurations that compile this generic file and from configurations where the fallback helpers are or are not suppressed. Runtime signals are early boot logs such as `NODE_DATA(n) allocated` and the one-time fallback warnings for unknown online or target nodes. A successful boot with initialized zones is the practical integration test.
