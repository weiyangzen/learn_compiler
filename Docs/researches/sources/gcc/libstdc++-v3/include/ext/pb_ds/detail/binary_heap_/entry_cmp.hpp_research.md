# Research: sources/gcc/libstdc++-v3/include/ext/pb_ds/detail/binary_heap_/entry_cmp.hpp

## Purpose
- Adapts the user comparator to the heap entry representation so the same heap logic works for direct-value and pointer-backed entries.

## Important APIs/Data Structures
- `entry_cmp` primary template and the `true` and `false` specializations, especially the nested `type` comparator for pointer-backed storage.
- Important data structure: `entry`, which is either a value object or a pointer to a separately allocated value.

## Control Flow
- Simple-value heaps use `Cmp_Fn` directly, while non-simple heaps create a wrapper that dereferences stored pointers before comparing.

## Dependencies
- Depends on allocator rebinding, `cond_dealtor`, `is_simple` type traits, and the local `entry_cmp`, `entry_pred`, and `resize_policy` helpers.
- Operational heap maintenance leans on `<algorithm>` primitives such as `make_heap`, `push_heap`, and `pop_heap` plus debug macros from `<debug/debug.h>`.

## Integration Points
- Forms the private implementation for pb_ds binary heap containers, with iterators and policies split across the sibling headers in `binary_heap_/`.
- Simple-value and pointer-stored modes share the same API surface but diverge through template specializations in the comparator, predicate, and iterator helpers.

## Risks
- Any mismatch between entry representation and comparator adaptation would invert heap ordering or dereference invalid data in non-simple mode.

## Test/Build Signals
- Compilation through heap instantiations is the primary build signal because all behavior is header-only.
- Debug builds exercise heap-order assertions, resize-policy invariants, and iterator pointer arithmetic; trace hooks provide an additional manual inspection path when enabled.
