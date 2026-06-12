# Research: sources/gcc/libstdc++-v3/include/ext/pb_ds/detail/rb_tree_map_/rb_tree_.hpp
## Purpose
Primary implementation header for PBDS red-black trees (`rb_tree_map` and `rb_tree_set`). It wraps a shared binary-search-tree base with red-black-specific balancing, split/join, and validation logic.

## Important APIs/Data Structures
The class inherits from `bin_search_tree_map` or `bin_search_tree_set` depending on map/set mode.
Public APIs include constructors, `swap`, range copy, `insert`, `erase`, `join`, and `split`, plus map-style `operator[]`.
Private helpers include `insert_fixup`, `remove_fixup`, `split_min`, `join_imp`, `find_join_pos_right`, `find_join_pos_left`, `black_height`, and `split_at_node`.
The header node (`m_p_head` from the base) is central to iteration and root management.

## Control Flow
Raw ordering and basic search come from the binary-search-tree base, while this wrapper overlays red-black balancing. Insertions color new nodes red then repair. Deletions splice out a physical node and repair black height if a black node was removed. Join and split are implemented with red-black-aware subtree surgery rather than full rebuilds.

## Dependencies
Depends on standard policy headers, the binary-search-tree base from `standard_policies.hpp`, and the implementation fragments for construction, insertion, erasure, debugging, split/join, and small helper info.

## Integration Points
Acts as the hub for the `rb_tree_map_` family. External PBDS tree dispatch reaches this class through tag-based traits, and node-update policies are layered through the inherited base tree.

## Risks
This wrapper is thin enough that many semantics come from the shared base, but the balancing and split/join paths are still intricate. The SGI-style header-node convention is a cross-cutting assumption that must remain synchronized across iteration, validation, and structural updates.

## Test/Build Signals
Key signals are successful map/set instantiation, correct balancing under heavy mutation, and working split/join on disjoint ordered trees with `_GLIBCXX_DEBUG` validation enabled.
