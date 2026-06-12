# Research: sources/gcc/libstdc++-v3/include/ext/pb_ds/detail/binary_heap_/constructors_destructor_fn_imps.hpp

## Purpose
- Implements allocator statics, range copying, construction, swapping, and destruction for the binary heap backend.

## Important APIs/Data Structures
- `copy_from_range`, constructors, `swap`, `value_swap`, destructor, and static allocators `s_entry_allocator` and `s_value_allocator`.
- Key state is the allocated entry array plus logical and actual sizes.

## Control Flow
- Construction allocates the initial array using `resize_policy::min_size`; copy construction rebuilds from iterators under exception cleanup; destruction erases each stored element then frees the array.
- `value_swap` exchanges array pointers, sizes, and resize-policy state while the public `swap` also exchanges comparator-base state.

## Dependencies
- Depends on allocator rebinding, `cond_dealtor`, `is_simple` type traits, and the local `entry_cmp`, `entry_pred`, and `resize_policy` helpers.
- Operational heap maintenance leans on `<algorithm>` primitives such as `make_heap`, `push_heap`, and `pop_heap` plus debug macros from `<debug/debug.h>`.

## Integration Points
- Forms the private implementation for pb_ds binary heap containers, with iterators and policies split across the sibling headers in `binary_heap_/`.
- Simple-value and pointer-stored modes share the same API surface but diverge through template specializations in the comparator, predicate, and iterator helpers.

## Risks
- Copy construction must destroy partially copied entries correctly in both simple and non-simple storage modes.
- The destructor assumes `erase_at` knows whether an entry owns a separate allocated value object.

## Test/Build Signals
- Compilation through heap instantiations is the primary build signal because all behavior is header-only.
- Debug builds exercise heap-order assertions, resize-policy invariants, and iterator pointer arithmetic; trace hooks provide an additional manual inspection path when enabled.
