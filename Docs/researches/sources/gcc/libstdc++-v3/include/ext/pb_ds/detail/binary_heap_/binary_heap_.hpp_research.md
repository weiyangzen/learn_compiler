# Research: sources/gcc/libstdc++-v3/include/ext/pb_ds/detail/binary_heap_/binary_heap_.hpp

## Purpose
- Defines the binary heap implementation class, its storage model, public API, and the private helper surface split across sibling headers.

## Important APIs/Data Structures
- Public APIs include `push`, `modify`, `top`, `pop`, `erase`, `erase_if`, `split`, `join`, iterator accessors, and comparator-policy accessors.
- Important data structures are the `m_a_entries` backing array, `m_size`, `m_actual_size`, and the `entry` representation that is either a value or a pointer depending on `is_simple`.

## Control Flow
- The class stores comparator and resize policy as base classes, then routes concrete operations into helper headers such as insert, erase, find, and split/join implementations.
- Heap-order maintenance uses STL heap primitives for global rebuilds and local `fix` logic for updates or arbitrary erasure.

## Dependencies
- Depends on allocator rebinding, `cond_dealtor`, `is_simple` type traits, and the local `entry_cmp`, `entry_pred`, and `resize_policy` helpers.
- Operational heap maintenance leans on `<algorithm>` primitives such as `make_heap`, `push_heap`, and `pop_heap` plus debug macros from `<debug/debug.h>`.

## Integration Points
- Forms the private implementation for pb_ds binary heap containers, with iterators and policies split across the sibling headers in `binary_heap_/`.
- Simple-value and pointer-stored modes share the same API surface but diverge through template specializations in the comparator, predicate, and iterator helpers.

## Risks
- The dual storage mode means every iterator, comparator, and erase path has to respect both raw-value and pointer-backed entries.
- Capacity management is policy-driven, so resize bugs can corrupt pointer stability or make heap algorithms run on invalid ranges.

## Test/Build Signals
- Compilation through heap instantiations is the primary build signal because all behavior is header-only.
- Debug builds exercise heap-order assertions, resize-policy invariants, and iterator pointer arithmetic; trace hooks provide an additional manual inspection path when enabled.
