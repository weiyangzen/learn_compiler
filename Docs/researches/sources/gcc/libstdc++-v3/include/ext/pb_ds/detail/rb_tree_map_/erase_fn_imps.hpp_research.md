# Research: sources/gcc/libstdc++-v3/include/ext/pb_ds/detail/rb_tree_map_/erase_fn_imps.hpp
## Purpose
Implements all deletion paths for the red-black tree, including key/iterator erasure, predicate erasure, node unlinking, and red-black delete fixup.

## Important APIs/Data Structures
`erase(key)` resolves through `find`.
Iterator and reverse-iterator erase compute the successor, remove the node, and return the next iterator.
`remove_node` performs the standard RB-tree transplant logic, handling the cases where the erased node has zero, one, or two children.
`remove_fixup` restores red-black invariants using sibling recoloring and rotations.
`update_to_top` from the base is called after structural rewiring so node-update metadata remains correct.

## Control Flow
Deletion first updates cached min/max state, then chooses the physical node `p_y` to splice out. If the target has two children, the in-order successor is swapped into place structurally. After rewiring, metadata is refreshed along the affected ancestor path. If the removed node was black, `remove_fixup` runs the classical CLRS-style cases until black-height balance is restored.

## Dependencies
Depends on base-tree search/iteration, rotations from the base class, cached-boundary maintenance, and `is_effectively_black` from `info_fn_imps.hpp`.

## Integration Points
This is the main destructive algorithm for the red-black tree family and is coupled to insertion fixup, split/join, and any node-update policy layered over the base binary search tree.

## Risks
Pointer and color bookkeeping are dense, especially in the two-child deletion path and the mirrored fixup cases. A missed parent update or wrong color transfer would silently violate balancing invariants until debug validation catches it.

## Test/Build Signals
Strong signals are correct iteration after deleting leaves, internal nodes, the root, and boundary nodes, plus clean debug validation after long mixed insert/delete workloads.
