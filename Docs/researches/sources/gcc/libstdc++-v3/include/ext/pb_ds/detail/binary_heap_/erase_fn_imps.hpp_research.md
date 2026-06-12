# Research: sources/gcc/libstdc++-v3/include/ext/pb_ds/detail/binary_heap_/erase_fn_imps.hpp

## Purpose
- Implements element destruction, `pop`, arbitrary erasure, bulk predicate erasure, and shrink-on-erase behavior.

## Important APIs/Data Structures
- `clear`, `erase_at`, `pop`, `erase_if`, `erase(point_iterator)`, `resize_for_erase_if_needed`, and `partition`.
- Important structures are the backing array, the size counters, and the `entry_pred` adapter used for partitioning.

## Control Flow
- Single-element erase swaps the target with the last live entry, destroys the tail slot, optionally shrinks capacity, decrements size, and then repairs heap order with `fix`.
- Bulk erase partitions the array by predicate, destroys the tail segment, reallocates to a tighter array when possible, and rebuilds the heap with `make_heap()`.

## Dependencies
- Depends on allocator rebinding, `cond_dealtor`, `is_simple` type traits, and the local `entry_cmp`, `entry_pred`, and `resize_policy` helpers.
- Operational heap maintenance leans on `<algorithm>` primitives such as `make_heap`, `push_heap`, and `pop_heap` plus debug macros from `<debug/debug.h>`.

## Integration Points
- Forms the private implementation for pb_ds binary heap containers, with iterators and policies split across the sibling headers in `binary_heap_/`.
- Simple-value and pointer-stored modes share the same API surface but diverge through template specializations in the comparator, predicate, and iterator helpers.

## Risks
- Because erasure swaps raw entries around, iterator invalidation is immediate and easy to overlook in consuming code.
- Shrink logic intentionally ignores exceptions, so callers get best-effort capacity reduction rather than strict postconditions about `m_actual_size`.

## Test/Build Signals
- Compilation through heap instantiations is the primary build signal because all behavior is header-only.
- Debug builds exercise heap-order assertions, resize-policy invariants, and iterator pointer arithmetic; trace hooks provide an additional manual inspection path when enabled.
