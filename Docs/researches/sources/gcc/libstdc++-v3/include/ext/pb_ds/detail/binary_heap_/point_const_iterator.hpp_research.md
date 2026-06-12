# Research: sources/gcc/libstdc++-v3/include/ext/pb_ds/detail/binary_heap_/point_const_iterator.hpp

## Purpose
- Defines the point iterator used by `push`, `find`-like APIs, and the const-iterator base for direct access to heap entries.

## Important APIs/Data Structures
- `binary_heap_point_const_iterator_`, dereference operators, equality operators, and the internal `to_ptr(true_type/false_type)` dispatch.
- Stores a single `entry_pointer` and interprets it differently for simple and non-simple heaps.

## Control Flow
- Dereference validates that the iterator is non-null, then either returns the entry itself or dereferences the stored pointer-to-value depending on `Simple`.

## Dependencies
- Depends on allocator rebinding, `cond_dealtor`, `is_simple` type traits, and the local `entry_cmp`, `entry_pred`, and `resize_policy` helpers.
- Operational heap maintenance leans on `<algorithm>` primitives such as `make_heap`, `push_heap`, and `pop_heap` plus debug macros from `<debug/debug.h>`.

## Integration Points
- Forms the private implementation for pb_ds binary heap containers, with iterators and policies split across the sibling headers in `binary_heap_/`.
- Simple-value and pointer-stored modes share the same API surface but diverge through template specializations in the comparator, predicate, and iterator helpers.

## Risks
- The exposed `m_p_e` member makes this type intentionally transparent for sibling helpers but also tightly couples every user to array-pointer validity.

## Test/Build Signals
- Compilation through heap instantiations is the primary build signal because all behavior is header-only.
- Debug builds exercise heap-order assertions, resize-policy invariants, and iterator pointer arithmetic; trace hooks provide an additional manual inspection path when enabled.
