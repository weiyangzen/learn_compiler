# Research: sources/gcc/libstdc++-v3/include/ext/pb_ds/detail/rb_tree_map_/node.hpp
## Purpose
Defines the node type stored by the PBDS red-black tree, with and without metadata.

## Important APIs/Data Structures
`rb_tree_node_` stores left/right/parent pointers, subtree size, value, color bit `m_red`, and optional metadata.
`special()` exposes the color bit through the shared PBDS node interface.
`get_metadata()` is available only in the metadata-bearing primary template.
There is a `null_type` specialization that drops the metadata field and accessors.

## Control Flow
No runtime algorithms are implemented here; this is a structural definition. Conditional trace support prints node values, color, and metadata when tree tracing is enabled.

## Dependencies
Depends on `null_node_metadata.hpp` and allocator rebinding utilities supplied elsewhere in PBDS.

## Integration Points
Used by `traits.hpp` and the base binary-search-tree/red-black-tree code to instantiate concrete node storage. Every insert/erase/fixup path in the family manipulates this structure directly.

## Risks
The layout mixes balancing state, subtree-size accounting, and optional metadata in a single node object. Any consumer that assumes metadata exists must route through the correct template specialization.

## Test/Build Signals
Signals are successful instantiation for metadata and no-metadata trees, plus correct tracing and metadata access in policy-enabled builds.
