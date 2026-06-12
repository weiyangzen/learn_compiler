# Research: sources/gcc/libstdc++-v3/include/ext/pb_ds/detail/splay_tree_/erase_fn_imps.hpp

## Purpose
Implements removal paths, including single-element erase, bulk erase, and cleanup/rebuilding steps after deletions.

## Important APIs/Data Structures
Declared classes/structs:
- `for`
Primary functions/methods:
- `erase`
- `if`
- `PB_DS_ASSERT_VALID`
- `erase_node`
- `return`
- `erase_if`
- `while`
- `_GLIBCXX_DEBUG_ASSERT`
- `splay`
- `update_min_max_for_erased_node`

## Control Flow
- `erase(key)` resolves the key to a node and then delegates actual unlinking to `erase_node`.
- `erase_node` splays the target to the root, detaches its left and right subtrees, and rebuilds the tree by promoting the leftmost/rightmost bridge node as needed.
- `erase_if` is iterator-driven and repeatedly erases matching nodes, which means every removal can trigger a fresh splay and metadata walk.

## Dependencies
- The owning container depends heavily on adjacent detail headers in the same directory; this file is one partition inside a larger header-only implementation unit.

## Integration Points
Integrates with `bin_search_tree_` machinery, node-update policies, iterator types, and set/map wrappers selected by `tree_traits`. Public tree containers see this file only indirectly through the `splay_tree_tag` dispatch path.

## Risks
- Tree code mutates parent/child links aggressively, so iterator validity and header sentinel correctness are the main structural risk areas.

## Test/Build Signals
- Contains `_GLIBCXX_DEBUG` paths, so debug builds exercise extra invariant checks and are the clearest signal for structural regressions.
- This is template code with header-only definitions, so successful compilation of representative instantiations is itself an important build signal.
