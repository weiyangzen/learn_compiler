# Research: sources/gcc/libstdc++-v3/src/c++98/tree.cc

## Purpose
This file implements the low-level red-black tree algorithms used by ordered associative containers in libstdc++.

## Important APIs/Data Structures
- `_Rb_tree_increment` / `_Rb_tree_decrement`
- `local_Rb_tree_rotate_left` / `local_Rb_tree_rotate_right`
- `_Rb_tree_insert_and_rebalance`
- `_Rb_tree_rebalance_for_erase`
- `_Rb_tree_black_count`
- `_Rb_tree_node_base` and header sentinel fields `_M_parent`, `_M_left`, `_M_right`, `_M_color`

## Control Flow
Major algorithmic flows:
1. Increment/decrement navigate successor/predecessor relationships, including special handling for the header sentinel.
2. Left/right rotations rewire parent/child relationships while updating the root when necessary.
3. `_Rb_tree_insert_and_rebalance()` inserts a red node, updates leftmost/rightmost sentinels, then restores RB invariants via recoloring and rotations.
4. `_Rb_tree_rebalance_for_erase()` handles the standard erase cases: zero/one/two children, successor substitution, sentinel maintenance, and black-height repair.
5. `_Rb_tree_black_count()` walks to the root counting black nodes, mainly for invariant checking.

## Dependencies
- `<bits/stl_tree.h>`

## Integration Points
- Core implementation substrate for `std::map`, `std::set`, `std::multimap`, and `std::multiset`.
- Also maintains backward compatibility exports for non-static rotate helpers when inline versioning is disabled.

## Risks
- This is core balancing logic; any bug causes container corruption or invalid iterator behavior.
- Header sentinel handling is subtle, especially around erase and begin/end iteration.

## Test/Build Signals
- Essential tests include insertion/erase balancing, iterator traversal, extremal-node maintenance, and invariant checking over randomized container operations.
