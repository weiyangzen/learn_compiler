# Research: sources/gcc/libstdc++-v3/include/ext/pb_ds/detail/rb_tree_map_/debug_fn_imps.hpp
## Purpose
Implements debug-only validation of red-black tree invariants on top of the base binary-search-tree checks.

## Important APIs/Data Structures
`assert_node_consistent` recursively verifies equal black height on left and right subtrees and checks that red nodes have effectively black children.
`assert_valid` validates the base tree, confirms the header sentinel is red, confirms the real root is black when present, and then checks the full subtree.
`is_effectively_black` from the info file is a key helper.

## Control Flow
Validation is recursive. Each subtree returns its black height so the caller can compare left and right counts. Red nodes trigger additional child-color checks before the black-height value is propagated upward.

## Dependencies
Compiled only in `_GLIBCXX_DEBUG`. Depends on base-tree validation, node color state, and `is_effectively_black`.

## Integration Points
Backs `PB_DS_ASSERT_VALID` across insertion, erasure, and split/join operations in the red-black tree family.

## Risks
The checks are comprehensive but recursive, so debug cost grows with tree size. They also assume the header sentinel and null-child treatment stay aligned with the rest of the implementation.

## Test/Build Signals
Signals are clean debug runs through insert/delete/join/split sequences and assertion failures when red-black invariants are intentionally broken.
