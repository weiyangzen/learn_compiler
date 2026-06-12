# Research: sources/gcc/libstdc++-v3/include/ext/pb_ds/detail/splay_tree_/node.hpp

## Purpose
Defines the node layout used by the container, including linkage fields and optional metadata storage.

## Important APIs/Data Structures
Declared classes/structs:
- `for`
- `Metadata`
- `splay_tree_node_`
Primary functions/methods:
- `trace`
- `special`
- `get_metadata`
Representative type aliases:
- `typedef Value_Type value_type`
- `typedef Metadata metadata_type`
- `typedef typename rebind_traits<_Alloc, splay_tree_node_>::pointer`
- `typedef typename rebind_traits<_Alloc, splay_tree_node_>::size_type`
- `typedef typename rebind_traits<_Alloc, metadata_type>::reference`
- `typedef typename rebind_traits<_Alloc, metadata_type>::const_reference`
- `typedef Value_Type value_type`
- `typedef null_type metadata_type`

## Control Flow
- Key entry points in this file are `trace, special, get_metadata`.
- The implementation is header-only, so callers instantiate these templates inline and control flow is composed directly into the owning container's mutation or query path.
- Most state changes are guarded by debug assertions or trace macros rather than separate runtime validation layers.

## Dependencies
- The owning container depends heavily on adjacent detail headers in the same directory; this file is one partition inside a larger header-only implementation unit.

## Integration Points
Integrates with `bin_search_tree_` machinery, node-update policies, iterator types, and set/map wrappers selected by `tree_traits`. Public tree containers see this file only indirectly through the `splay_tree_tag` dispatch path.

## Risks
- Tree code mutates parent/child links aggressively, so iterator validity and header sentinel correctness are the main structural risk areas.

## Test/Build Signals
- Has optional `PB_DS_*TRACE_*` hooks that can emit internal state during targeted debugging runs.
- This is template code with header-only definitions, so successful compilation of representative instantiations is itself an important build signal.
