# Research: sources/gcc/libstdc++-v3/include/ext/pb_ds/detail/binary_heap_/info_fn_imps.hpp

## Purpose
- Supplies constant-time heap information queries for emptiness, live size, and allocator capacity.

## Important APIs/Data Structures
- `empty`, `size`, and `max_size`.
- Reads `m_size` and allocator capacity without touching heap order.

## Control Flow
- Each accessor is a direct inline return of cached state.

## Dependencies
- Depends on allocator rebinding, `cond_dealtor`, `is_simple` type traits, and the local `entry_cmp`, `entry_pred`, and `resize_policy` helpers.
- Operational heap maintenance leans on `<algorithm>` primitives such as `make_heap`, `push_heap`, and `pop_heap` plus debug macros from `<debug/debug.h>`.

## Integration Points
- Forms the private implementation for pb_ds binary heap containers, with iterators and policies split across the sibling headers in `binary_heap_/`.
- Simple-value and pointer-stored modes share the same API surface but diverge through template specializations in the comparator, predicate, and iterator helpers.

## Risks
- These accessors reflect logical state only if insert, erase, and resize paths keep `m_size` and allocator ownership synchronized.

## Test/Build Signals
- Compilation through heap instantiations is the primary build signal because all behavior is header-only.
- Debug builds exercise heap-order assertions, resize-policy invariants, and iterator pointer arithmetic; trace hooks provide an additional manual inspection path when enabled.
