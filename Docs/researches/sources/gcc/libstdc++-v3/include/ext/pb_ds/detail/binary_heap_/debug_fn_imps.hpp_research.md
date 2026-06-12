# Research: sources/gcc/libstdc++-v3/include/ext/pb_ds/detail/binary_heap_/debug_fn_imps.hpp

## Purpose
- Checks binary-heap invariants and resize-policy state in debug builds.

## Important APIs/Data Structures
- `assert_valid` plus implicit use of `left_child`, `right_child`, `parent`, `entry_cmp`, and `resize_policy::assert_valid`.

## Control Flow
- The routine validates allocator ownership when regression hooks are enabled, then walks every live heap slot to ensure parent-child ordering and child-parent index relationships.

## Dependencies
- Depends on allocator rebinding, `cond_dealtor`, `is_simple` type traits, and the local `entry_cmp`, `entry_pred`, and `resize_policy` helpers.
- Operational heap maintenance leans on `<algorithm>` primitives such as `make_heap`, `push_heap`, and `pop_heap` plus debug macros from `<debug/debug.h>`.

## Integration Points
- Forms the private implementation for pb_ds binary heap containers, with iterators and policies split across the sibling headers in `binary_heap_/`.
- Simple-value and pointer-stored modes share the same API surface but diverge through template specializations in the comparator, predicate, and iterator helpers.

## Risks
- The validation assumes the backing array is contiguous and sized correctly, so memory-management regressions can trip here before a higher-level heap operation fails.

## Test/Build Signals
- Compilation through heap instantiations is the primary build signal because all behavior is header-only.
- Debug builds exercise heap-order assertions, resize-policy invariants, and iterator pointer arithmetic; trace hooks provide an additional manual inspection path when enabled.
