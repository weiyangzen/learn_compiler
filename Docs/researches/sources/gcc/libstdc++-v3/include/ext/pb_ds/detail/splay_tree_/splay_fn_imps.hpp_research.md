# Research: sources/gcc/libstdc++-v3/include/ext/pb_ds/detail/splay_tree_/splay_fn_imps.hpp

## Purpose
Implements the splay rotations and the top-down/bottom-up reattachment logic that keeps recently accessed nodes near the root.

## Important APIs/Data Structures
Declared classes/structs:
- `for`
Primary functions/methods:
- `splay`
- `while`
- `assert_special_imp`
- `PB_DS_ASSERT_BASE_NODE_CONSISTENT`
- `if`
- `rotate_parent`
- `_GLIBCXX_DEBUG_ASSERT`
- `recursive_count`
- `splay_zig_zag_left`
- `splay_zig_zag_right`

## Control Flow
- `splay` climbs from the accessed node to the header, choosing zig-zig or zig-zag steps according to the local parent/grandparent shape.
- Helper routines such as `splay_zig_zag_left` and `splay_zig_zig_right` rewrite a small three-node neighborhood, while `splay_zz_start` and `splay_zz_end` reconnect the rotated fragment to the outer tree.
- After each structural change, subtree metadata and header-relative links must remain consistent for iterators and node updates.

## Dependencies
- The owning container depends heavily on adjacent detail headers in the same directory; this file is one partition inside a larger header-only implementation unit.

## Integration Points
Integrates with `bin_search_tree_` machinery, node-update policies, iterator types, and set/map wrappers selected by `tree_traits`. Public tree containers see this file only indirectly through the `splay_tree_tag` dispatch path.

## Risks
- Tree code mutates parent/child links aggressively, so iterator validity and header sentinel correctness are the main structural risk areas.

## Test/Build Signals
- Contains `_GLIBCXX_DEBUG` paths, so debug builds exercise extra invariant checks and are the clearest signal for structural regressions.
