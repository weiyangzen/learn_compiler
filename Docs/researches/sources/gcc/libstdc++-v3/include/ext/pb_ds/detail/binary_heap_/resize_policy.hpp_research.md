# Research: sources/gcc/libstdc++-v3/include/ext/pb_ds/detail/binary_heap_/resize_policy.hpp

## Purpose
- Implements the local capacity policy used by the binary heap to decide when and how to grow or shrink its backing array.

## Important APIs/Data Structures
- `resize_needed_for_grow`, `resize_needed_for_shrink`, `get_new_size_for_grow`, `get_new_size_for_shrink`, `get_new_size_for_arbitrary`, and the `notify_*` hooks.
- Key data are `m_grow_size`, `m_shrink_size`, the `factor` of 2, and the `ratio` of 8.

## Control Flow
- The policy tracks thresholds, doubles capacity on growth, shrinks by halves down to `min_size`, and can rebase itself around an arbitrary actual size after clear, split, or join.

## Dependencies
- Depends on allocator rebinding, `cond_dealtor`, `is_simple` type traits, and the local `entry_cmp`, `entry_pred`, and `resize_policy` helpers.
- Operational heap maintenance leans on `<algorithm>` primitives such as `make_heap`, `push_heap`, and `pop_heap` plus debug macros from `<debug/debug.h>`.

## Integration Points
- Forms the private implementation for pb_ds binary heap containers, with iterators and policies split across the sibling headers in `binary_heap_/`.
- Simple-value and pointer-stored modes share the same API surface but diverge through template specializations in the comparator, predicate, and iterator helpers.

## Risks
- Threshold mistakes would not just waste space; they would break the preconditions of reallocation code that trusts these helpers to describe the live capacity window.

## Test/Build Signals
- Compilation through heap instantiations is the primary build signal because all behavior is header-only.
- Debug builds exercise heap-order assertions, resize-policy invariants, and iterator pointer arithmetic; trace hooks provide an additional manual inspection path when enabled.
