# Research: sources/gcc/libstdc++-v3/include/ext/pb_ds/detail/binary_heap_/entry_pred.hpp

## Purpose
- Adapts predicates used by erase and split operations to the heap entry representation.

## Important APIs/Data Structures
- `entry_pred` primary template and specializations, especially the nested wrapper `type` that dereferences pointer-backed entries before evaluating `Pred`.

## Control Flow
- Like `entry_cmp`, the simple case uses the predicate as-is and the non-simple case wraps it so bulk operations can treat the entry array uniformly.

## Dependencies
- Depends on allocator rebinding, `cond_dealtor`, `is_simple` type traits, and the local `entry_cmp`, `entry_pred`, and `resize_policy` helpers.
- Operational heap maintenance leans on `<algorithm>` primitives such as `make_heap`, `push_heap`, and `pop_heap` plus debug macros from `<debug/debug.h>`.

## Integration Points
- Forms the private implementation for pb_ds binary heap containers, with iterators and policies split across the sibling headers in `binary_heap_/`.
- Simple-value and pointer-stored modes share the same API surface but diverge through template specializations in the comparator, predicate, and iterator helpers.

## Risks
- Predicate adaptation bugs would cause `erase_if` and `split` to partition the wrong subset or dereference stale pointers.

## Test/Build Signals
- Compilation through heap instantiations is the primary build signal because all behavior is header-only.
- Debug builds exercise heap-order assertions, resize-policy invariants, and iterator pointer arithmetic; trace hooks provide an additional manual inspection path when enabled.
