# Research: sources/gcc/libitm/aatree.cc

## Purpose
Implements the balancing and core search/update logic for libitm's templated AA tree, a simplified balanced binary tree used inside the transactional memory runtime.

## Important APIs/Data Structures
Key methods defined here are `aa_node_base::skew`, `aa_node_base::split`, `aa_node_base::decrease_level`, `aa_tree_key<KEY>::find`, `insert_1`, `insert`, `erase_1`, and `erase`. The file also defines the sentinel `aa_node_base::s_nil` and explicitly instantiates `aa_tree_key<uintptr_t>`.

## Control Flow
The sentinel `s_nil` removes null-child special cases by pointing leaves at a shared level-zero node. Insertions recurse down the tree according to `n->key > t->key`, splice in the new node at a nil child, and rebalance on unwinding via `skew` then `split`. Deletion descends to the target key, removes either the leaf directly or replaces the node with an extracted predecessor/successor from a subtree, then rebalances using `decrease_level`, `skew`, and `split` sequences on the way back up. `find` performs an iterative binary walk until either a key match or `s_nil` is reached.

## Dependencies
Includes `libitm_i.h`, which in turn supplies the runtime environment, memory helpers, visibility macros, and the template declarations from `aatree.h`.

## Integration Points
This is the executable half of the AA-tree abstraction declared in `aatree.h`. `Makefile.am` includes it in `libitm_la_SOURCES`, so it is part of the core libitm library rather than a test-only helper.

## Risks
Duplicate keys are not replaced or rejected: because the insertion direction is `n->key > t->key`, equal keys always recurse left and produce another node with the same key. That is a deliberate or accidental multikey behavior callers must understand. Balancing logic is compact and pointer-heavy, so small changes can corrupt the tree. Recursive insert/erase depth is logarithmic for balanced trees but still uses recursion.

## Test/Build Signals
Build integration is explicit in `libitm/Makefile.am` and `Makefile.in`. There is no direct testsuite file in the provided set, so confidence comes from the contained, well-known AA-tree algorithm structure and libitm integration.
