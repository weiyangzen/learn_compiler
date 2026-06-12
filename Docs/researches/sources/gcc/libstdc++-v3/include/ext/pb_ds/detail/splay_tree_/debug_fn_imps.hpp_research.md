# Research: sources/gcc/libstdc++-v3/include/ext/pb_ds/detail/splay_tree_/debug_fn_imps.hpp

## Purpose
Defines debug-only structural validation helpers used under `_GLIBCXX_DEBUG` to check invariants after mutations.

## Important APIs/Data Structures
Declared classes/structs:
- `for`
Primary functions/methods:
- `assert_valid`
- `assert_special_imp`
- `if`
- `PB_DS_DEBUG_VERIFY`

## Control Flow
- Key entry points in this file are `assert_valid, assert_special_imp, if, PB_DS_DEBUG_VERIFY`.
- The implementation is header-only, so callers instantiate these templates inline and control flow is composed directly into the owning container's mutation or query path.
- Most state changes are guarded by debug assertions or trace macros rather than separate runtime validation layers.

## Dependencies
- The owning container depends heavily on adjacent detail headers in the same directory; this file is one partition inside a larger header-only implementation unit.

## Integration Points
Integrates with `bin_search_tree_` machinery, node-update policies, iterator types, and set/map wrappers selected by `tree_traits`. Public tree containers see this file only indirectly through the `splay_tree_tag` dispatch path.

## Risks
- Validation only exists in debug builds, so release builds rely entirely on the correctness of neighboring mutation code.
- Tree code mutates parent/child links aggressively, so iterator validity and header sentinel correctness are the main structural risk areas.

## Test/Build Signals
- Contains `_GLIBCXX_DEBUG` paths, so debug builds exercise extra invariant checks and are the clearest signal for structural regressions.
- The presence of `assert_valid` indicates the maintainers expect post-mutation invariant checks to be meaningful when assertions are enabled.
