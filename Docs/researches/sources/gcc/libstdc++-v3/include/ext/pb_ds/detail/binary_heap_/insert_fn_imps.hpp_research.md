# Research: sources/gcc/libstdc++-v3/include/ext/pb_ds/detail/binary_heap_/insert_fn_imps.hpp

## Purpose
- Implements insertion, in-place modification, growth resizing, and local heap repair for the binary heap.

## Important APIs/Data Structures
- `push`, `insert_value`, `resize_for_insert_if_needed`, `modify`, `fix`, and `swap_value_imp` overloads.
- Important data structures are the entry array and the comparator wrapper that decides whether elements bubble up or down.

## Control Flow
- Insertion grows the array if needed, stores the new entry in the next free slot, then calls `push_heap` or `fix` to restore heap order.
- `fix` first tries a bubble-up path from the modified position and otherwise runs a bubble-down loop that chooses the larger child according to `entry_cmp`.

## Dependencies
- Depends on allocator rebinding, `cond_dealtor`, `is_simple` type traits, and the local `entry_cmp`, `entry_pred`, and `resize_policy` helpers.
- Operational heap maintenance leans on `<algorithm>` primitives such as `make_heap`, `push_heap`, and `pop_heap` plus debug macros from `<debug/debug.h>`.

## Integration Points
- Forms the private implementation for pb_ds binary heap containers, with iterators and policies split across the sibling headers in `binary_heap_/`.
- Simple-value and pointer-stored modes share the same API surface but diverge through template specializations in the comparator, predicate, and iterator helpers.

## Risks
- `modify` can move an element in either direction, so `fix` must correctly handle both cases for both storage modes.
- Growth resizing copies raw entries into a fresh array and rebuilds heap order, which means pointer-based iterators are invalidated even when values themselves do not move logically.

## Test/Build Signals
- Compilation through heap instantiations is the primary build signal because all behavior is header-only.
- Debug builds exercise heap-order assertions, resize-policy invariants, and iterator pointer arithmetic; trace hooks provide an additional manual inspection path when enabled.
