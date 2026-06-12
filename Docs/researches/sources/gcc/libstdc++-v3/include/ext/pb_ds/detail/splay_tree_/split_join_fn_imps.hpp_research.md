# Research: sources/gcc/libstdc++-v3/include/ext/pb_ds/detail/splay_tree_/split_join_fn_imps.hpp

## Purpose
Implements split/join operations that restructure the container while preserving its invariants.

## Important APIs/Data Structures
Declared classes/structs:
- `for`
Primary functions/methods:
- `join`
- `PB_DS_ASSERT_VALID`
- `if`
- `_GLIBCXX_DEBUG_ASSERT`
- `join_finish`
- `split`
- `splay`
- `split_finish`

## Control Flow
- `join` splays the maximum node of the left tree so its right child slot becomes the attachment point for the entire right tree.
- `split` splays the first node at or above the split key and then detaches either the left or right side into `other`, depending on the comparison result.

## Dependencies
- The owning container depends heavily on adjacent detail headers in the same directory; this file is one partition inside a larger header-only implementation unit.

## Integration Points
Integrates with `bin_search_tree_` machinery, node-update policies, iterator types, and set/map wrappers selected by `tree_traits`. Public tree containers see this file only indirectly through the `splay_tree_tag` dispatch path.

## Risks
- Split/join code is pointer-heavy and easy to break with off-by-one sentinel handling or stale metadata updates.
- Tree code mutates parent/child links aggressively, so iterator validity and header sentinel correctness are the main structural risk areas.

## Test/Build Signals
- Contains `_GLIBCXX_DEBUG` paths, so debug builds exercise extra invariant checks and are the clearest signal for structural regressions.
