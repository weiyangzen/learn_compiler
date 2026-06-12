# Research: sources/gcc/libstdc++-v3/include/ext/pb_ds/detail/ov_tree_map_/ov_tree_map_.hpp
## Purpose
This is the primary implementation header for PBDS ordered-vector trees (`ov_tree_map` and `ov_tree_set`). It defines the class, its storage model, its iterator and policy interfaces, and wires in the per-topic implementation fragments.

## Important APIs/Data Structures
The class stores elements in a contiguous `m_a_values` vector, optional node-update metadata in `m_a_metadata`, a cached `m_end_it`, and `m_size`.
It inherits from `Cmp_Fn`, `Node_And_It_Traits::node_update`, and `types_traits`, so comparator and policy objects are embedded as base classes.
Public APIs include constructors, `swap`, `copy_from_range`, `size`/`empty`, `find`, bound queries, `insert`, `erase`, `split`, `join`, iterator access, and `operator[]` in map mode.
`cond_dtor` provides exception-safe cleanup for partially built contiguous arrays.

## Control Flow
The container treats the sorted value array as the source of truth. Search is done over linear storage, while policy traversal treats the same buffer as an implicit balanced tree rooted at the midpoint. Mutations generally rebuild all or part of the contiguous storage, then regenerate metadata from the implicit root. At the end of the file, the implementation is completed by including the specialized `_fn_imps.hpp` fragments.

## Dependencies
Pulls in PBDS exceptions, tree policies, equality adapters, trait utilities, optional trace/debug bases, standard `<map>/<set>` helpers, and the implementation fragments for construction, iteration, debugging, erase/insert, info, and split/join.

## Integration Points
Serves as the hub for the whole `ov_tree_map_` directory. `traits.hpp` supplies the node-iterator and node-update types expected here. External PBDS tree dispatch code instantiates this class through tag-based traits. User-defined node-update policies integrate through the inherited `node_update` base and the recursive `update` traversal.

## Risks
Because the representation is array-backed, insertions and erasures are not tree-rotation based and can become O(n) rebuilds. Iterator invalidation is broad after structural mutation. The implicit-tree view is also subtle: policy consumers see a tree abstraction that must remain perfectly aligned with the contiguous array layout.

## Test/Build Signals
Header-only template implementation. Successful builds require all included `_fn_imps.hpp` fragments to stay macro-compatible with this class definition. `_GLIBCXX_DEBUG` and optional trace modes provide the strongest runtime signals. Regression signals include correct ordered lookup, consistent policy metadata, and split/join behavior that preserves sorted disjoint ranges.
