# Research: sources/linux/lib/maple_tree.c

## Purpose
This file implements the Linux Maple Tree, a range-oriented B-tree-like indexed container used for storing pointer entries over unsigned long indices and index ranges. It supports lookup, insertion, replacement, erasure, range iteration, empty-area allocation, cyclic allocation, duplication, destruction, debug dumping, and structural validation. The implementation is designed for kernel concurrency patterns, including RCU-safe readers and lock-protected writers.

## Important APIs/Data Structures
The public API includes `mtree_load`, `mtree_store`, `mtree_store_range`, `mtree_insert`, `mtree_insert_range`, `mtree_erase`, `mtree_alloc_range`, `mtree_alloc_rrange`, `mtree_alloc_cyclic`, `mtree_dup`, `__mt_dup`, `mtree_destroy`, `__mt_destroy`, `mt_find`, and `mt_find_after`. State-oriented APIs include `mas_walk`, `mas_store`, `mas_store_gfp`, `mas_store_prealloc`, `mas_preallocate`, `mas_empty_area`, `mas_empty_area_rev`, `mas_next`, `mas_prev`, range variants, `mas_find`, reverse variants, `mas_pause`, `mas_destroy`, and `mas_nomem`.

Core data structures come from `linux/maple_tree.h`: `struct maple_tree`, `struct ma_state`, `struct ma_wr_state`, `struct maple_node`, encoded `struct maple_enode`, node types such as dense, leaf, range, and allocation-range nodes, and metadata arrays for slots, pivots, gaps, and minimum occupancy. The file owns the `maple_node_cache` slab cache and several node-geometry tables.

## Control Flow
Read paths build or reuse a `ma_state`, descend from the root through encoded node pointers, compare indices against pivots, and return leaf entries while updating state ranges. Write paths classify the requested operation into store types, precompute allocation needs, obtain nodes from the slab/sheaf allocator, and use copy/rebalance/split helpers to preserve tree invariants and RCU reader safety. Allocation searches use gap metadata in allocation-range nodes to find suitable empty spans forward or backward. Destruction marks nodes dead, walks subtrees, and frees through RCU or bulk slab APIs. Debug-only flows dump and validate parent links, pivots, gaps, limits, and null-entry layout.

## Dependencies
The implementation depends on `linux/maple_tree.h`, XArray helpers and error encoding, slab allocation, RCU primitives, barriers, tracepoints from `trace/events/maple_tree.h`, and debug configuration such as `CONFIG_DEBUG_MAPLE_TREE` and `CONFIG_DEBUG_VM_MAPLE_TREE`. It also relies on lock helpers and state macros defined by the Maple Tree headers.

## Integration Points
The exported APIs are consumed by kernel subsystems needing sparse or ranged pointer maps, especially memory-management style interval tracking. `maple_tree_init` creates the node cache during boot. Tracepoints expose read/write behavior. Debug exports such as `mt_dump`, `mt_validate`, `mas_dump`, and `mas_wr_dump` integrate with diagnostic builds. Allocation APIs expose ID-style allocation behavior over a range, including wrap tracking via tree flags.

## Risks
The main risks are invariant corruption in pivots, gaps, parent pointers, node type tagging, or metadata boundaries. RCU replacement requires careful ordering and dead-node handling; in-place append is a narrow exception. Store operations can overwrite multiple ranges, making split and rebalance logic high-risk. Encoded pointer values reserve low-bit patterns, so invalid client entries or missed reserved checks can break traversal. Allocation failure handling depends on correctly preserving state and retrying through `mas_nomem`.

## Test/Build Signals
This file is built as a core library component when Maple Tree support is enabled by the kernel configuration. Successful build requires the Maple Tree headers, trace event definitions, and slab APIs. Runtime signals include exported validation helpers in debug builds, tracepoints for read/write operations, and Maple Tree self-test counters under `CONFIG_DEBUG_MAPLE_TREE`.
