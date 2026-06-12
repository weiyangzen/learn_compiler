# Research: sources/gcc/libstdc++-v3/include/ext/pb_ds/detail/pat_trie_/split_fn_imps.hpp
## Purpose
Implements trie partitioning around a key boundary, creating a second Patricia trie while preserving compressed-prefix structure.

## Important APIs/Data Structures
`split` coordinates the operation using a `branch_bag` of preallocated internal nodes.
`split_prep` handles empty and boundary cases, finds the split leaf, and preallocates enough branch nodes along the ancestor chain.
`rec_split` recursively descends to the split point, moves right-side children into `other`, compresses unary nodes, and updates metadata.
`split_insert_branch` materializes or extends the right-hand trie with a new internal root when needed.

## Control Flow
The operation begins by finding the leaf at or just below the split boundary. During the recursive unwind, each visited internal node retains the left-side children in `*this` and transfers the right-side children into `other`. If the remaining left-side internal node has only one child, it is compressed away to preserve Patricia-trie invariants. At the end, both head sentinels recompute min/max caches and sizes.

## Dependencies
Depends on lower-bound search, internal-node child iterators and mutation helpers, branch preallocation, descendant lookup, and node-update callbacks.

## Integration Points
This file is the inverse of the join logic in `insert_join_fn_imps.hpp`. It is also tightly coupled to iterator correctness because it must leave both tries with valid head-sentinel caches and compressed prefixes.

## Risks
Split is algorithmically subtle: it mutates both tries recursively, allocates branch nodes ahead of time, and must compress away degenerate internal nodes afterward. Size and min/max recomputation happen late, so partial failures would be tricky if not for the preallocation strategy.

## Test/Build Signals
Signals include correct behavior when splitting before the minimum, after the maximum, inside shared-prefix regions, and at exact-key boundaries. Debug builds should confirm that both resulting tries preserve search and iteration invariants.
