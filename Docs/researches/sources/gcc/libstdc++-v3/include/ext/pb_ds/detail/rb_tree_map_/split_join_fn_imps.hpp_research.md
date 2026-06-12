# Research: sources/gcc/libstdc++-v3/include/ext/pb_ds/detail/rb_tree_map_/split_join_fn_imps.hpp

## Purpose
Implements split/join operations that restructure the container while preserving its invariants.

## Important APIs/Data Structures
Primary functions/methods:
- `join`
- `PB_DS_ASSERT_VALID`
- `if`
- `join_imp`
- `join_finish`
- `_GLIBCXX_DEBUG_ASSERT`
- `initialize_min_max`
- `PB_DS_STRUCT_ONLY_ASSERT_VALID`
- `update_to_top`
- `insert_fixup`

## Control Flow
- `join` first asks the shared binary-search-tree base whether the two trees can be merged, then removes the minimum node from `other`, attaches it between the two trees, updates metadata to the top, and runs red-black insertion fixup.
- `join_imp` chooses either a right-side or left-side splice depending on relative black heights, using `find_join_pos_right` or `find_join_pos_left` to preserve black-height balance before recoloring and fixup.
- `split` descends to the split point and then delegates to `split_at_node`, which rehomes subtrees and reinitializes min/max sentinels in both trees.

## Dependencies
- The owning container depends heavily on adjacent detail headers in the same directory; this file is one partition inside a larger header-only implementation unit.

## Integration Points
Integrates with the red-black-tree map/set implementation through the shared binary-search-tree base, sentinel head node, node-update callbacks, and debug-only invariant checks. The split/join file is used when higher-level tree containers expose structural partitioning APIs.

## Risks
- Split/join code is pointer-heavy and easy to break with off-by-one sentinel handling or stale metadata updates.
- Tree code mutates parent/child links aggressively, so iterator validity and header sentinel correctness are the main structural risk areas.

## Test/Build Signals
- Contains `_GLIBCXX_DEBUG` paths, so debug builds exercise extra invariant checks and are the clearest signal for structural regressions.
