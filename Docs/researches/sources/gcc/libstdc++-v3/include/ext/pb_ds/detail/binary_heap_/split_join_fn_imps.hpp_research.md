# Research: sources/gcc/libstdc++-v3/include/ext/pb_ds/detail/binary_heap_/split_join_fn_imps.hpp

## Purpose
- Implements predicate-based splitting and whole-heap joining by reallocating arrays and rebuilding heap order.

## Important APIs/Data Structures
- `split(Pred, binary_heap&)` and `join(binary_heap&)`.
- Uses `partition`, `entry_pred`, `make_heap`, and resize-policy helpers to allocate correctly sized destination arrays.

## Control Flow
- `split` partitions the source array, allocates fresh arrays for both heaps, copies entries into each side, updates sizes and capacities, then rebuilds heap order in both containers.
- `join` concatenates the two live entry ranges into a new array for the destination heap, resets the source to a minimum-size empty array, and rebuilds both heaps.

## Dependencies
- Depends on allocator rebinding, `cond_dealtor`, `is_simple` type traits, and the local `entry_cmp`, `entry_pred`, and `resize_policy` helpers.
- Operational heap maintenance leans on `<algorithm>` primitives such as `make_heap`, `push_heap`, and `pop_heap` plus debug macros from `<debug/debug.h>`.

## Integration Points
- Forms the private implementation for pb_ds binary heap containers, with iterators and policies split across the sibling headers in `binary_heap_/`.
- Simple-value and pointer-stored modes share the same API surface but diverge through template specializations in the comparator, predicate, and iterator helpers.

## Risks
- Both operations invalidate all iterators and point iterators because entry arrays are replaced wholesale.
- Exception handling focuses on allocation rollback; once copying starts, the code assumes raw entry moves are safe for the chosen storage representation.

## Test/Build Signals
- Compilation through heap instantiations is the primary build signal because all behavior is header-only.
- Debug builds exercise heap-order assertions, resize-policy invariants, and iterator pointer arithmetic; trace hooks provide an additional manual inspection path when enabled.
