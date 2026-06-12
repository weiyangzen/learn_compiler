# Research: sources/gcc/libstdc++-v3/include/ext/pb_ds/detail/binary_heap_/iterators_fn_imps.hpp

## Purpose
- Provides begin/end accessors over the contiguous heap storage.

## Important APIs/Data Structures
- `begin` and `end` in const and non-const forms.
- Constructs iterators directly from `m_a_entries` and `m_a_entries + m_size`.

## Control Flow
- The functions are thin wrappers that turn the live array range into iterator objects.

## Dependencies
- Depends on allocator rebinding, `cond_dealtor`, `is_simple` type traits, and the local `entry_cmp`, `entry_pred`, and `resize_policy` helpers.
- Operational heap maintenance leans on `<algorithm>` primitives such as `make_heap`, `push_heap`, and `pop_heap` plus debug macros from `<debug/debug.h>`.

## Integration Points
- Forms the private implementation for pb_ds binary heap containers, with iterators and policies split across the sibling headers in `binary_heap_/`.
- Simple-value and pointer-stored modes share the same API surface but diverge through template specializations in the comparator, predicate, and iterator helpers.

## Risks
- Traversal order follows physical array layout rather than heap priority order, which is easy to misunderstand if callers expect sorted iteration.

## Test/Build Signals
- Compilation through heap instantiations is the primary build signal because all behavior is header-only.
- Debug builds exercise heap-order assertions, resize-policy invariants, and iterator pointer arithmetic; trace hooks provide an additional manual inspection path when enabled.
