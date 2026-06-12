# Research: sources/gcc/libstdc++-v3/include/ext/pb_ds/detail/rb_tree_map_/info_fn_imps.hpp
## Purpose
Defines the helper predicate that treats null nodes as black for red-black balancing logic.

## Important APIs/Data Structures
`is_effectively_black(node_pointer)` returns true when the pointer is null or when the pointed node is black.
The helper abstracts a key red-black-tree convention used in delete fixup and debug checks.

## Control Flow
Constant-time boolean helper with no side effects.

## Dependencies
Depends on the node color field `m_red` defined in `node.hpp`.

## Integration Points
Used by both debug validation and deletion fixup to simplify null-child handling.

## Risks
Small but foundational. A wrong definition here would break every path that reasons about black height and deletion cases.

## Test/Build Signals
Signals are indirect: deletion fixup and debug invariant checks only behave correctly if null nodes are treated as black through this helper.
