# Research: sources/gcc/libstdc++-v3/include/ext/pb_ds/detail/binary_heap_/const_iterator.hpp

## Purpose
- Defines the forward const iterator that walks the heap array linearly rather than in priority order.

## Important APIs/Data Structures
- `binary_heap_const_iterator_`, `operator==`, `operator!=`, preincrement, postincrement, and the inherited dereference behavior from `binary_heap_point_const_iterator_`.
- The iterator stores an `entry_pointer` into the heap array and advances by incrementing that pointer.

## Control Flow
- Construction wraps the current array slot, dereference is delegated to the point iterator base, and `inc()` simply moves to the next entry slot.

## Dependencies
- Depends on allocator rebinding, `cond_dealtor`, `is_simple` type traits, and the local `entry_cmp`, `entry_pred`, and `resize_policy` helpers.
- Operational heap maintenance leans on `<algorithm>` primitives such as `make_heap`, `push_heap`, and `pop_heap` plus debug macros from `<debug/debug.h>`.

## Integration Points
- Forms the private implementation for pb_ds binary heap containers, with iterators and policies split across the sibling headers in `binary_heap_/`.
- Simple-value and pointer-stored modes share the same API surface but diverge through template specializations in the comparator, predicate, and iterator helpers.

## Risks
- This iterator exposes storage order, not sorted order, so callers must not assume traversal matches repeated `pop()`.
- Because it is a thin pointer wrapper, resizing or mutating the heap invalidates outstanding iterators aggressively.

## Test/Build Signals
- Compilation through heap instantiations is the primary build signal because all behavior is header-only.
- Debug builds exercise heap-order assertions, resize-policy invariants, and iterator pointer arithmetic; trace hooks provide an additional manual inspection path when enabled.
