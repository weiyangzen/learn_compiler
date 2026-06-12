# Research: sources/gcc/libstdc++-v3/include/ext/pb_ds/detail/binary_heap_/find_fn_imps.hpp

## Purpose
- Implements access to the maximum element and the index arithmetic shared by heap maintenance code.

## Important APIs/Data Structures
- `top`, `top_imp(true_type)`, `top_imp(false_type)`, `left_child`, `right_child`, and `parent`.
- The important representation detail is that the top entry may be a value or a pointer depending on storage mode.

## Control Flow
- `top()` checks validity and emptiness, then dispatches to the storage-mode-specific accessor that returns either `*m_a_entries` or `**m_a_entries`.
- Child and parent helpers compute standard binary-heap array indices.

## Dependencies
- Depends on allocator rebinding, `cond_dealtor`, `is_simple` type traits, and the local `entry_cmp`, `entry_pred`, and `resize_policy` helpers.
- Operational heap maintenance leans on `<algorithm>` primitives such as `make_heap`, `push_heap`, and `pop_heap` plus debug macros from `<debug/debug.h>`.

## Integration Points
- Forms the private implementation for pb_ds binary heap containers, with iterators and policies split across the sibling headers in `binary_heap_/`.
- Simple-value and pointer-stored modes share the same API surface but diverge through template specializations in the comparator, predicate, and iterator helpers.

## Risks
- Incorrect storage-mode dispatch would either return the wrong reference level or dereference garbage.
- Index helpers are tiny but central; any off-by-one error would cascade into all heap-order operations.

## Test/Build Signals
- Compilation through heap instantiations is the primary build signal because all behavior is header-only.
- Debug builds exercise heap-order assertions, resize-policy invariants, and iterator pointer arithmetic; trace hooks provide an additional manual inspection path when enabled.
