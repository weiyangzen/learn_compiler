# Research: sources/llvm-project/libcxx/include/__cxx03/__algorithm/stable_sort.h

## Purpose
`stable_sort.h` implements C++03 `std::stable_sort`, providing stable random-access sorting with insertion-sort base cases, temporary-buffer-assisted merge sorting, and in-place merge fallback.

## Important APIs/Data Structures
Important helpers include `__insertion_sort_move`, `__merge_move_construct`, `__merge_move_assign`, `__stable_sort`, `__stable_sort_move`, `__stable_sort_switch`, `__stable_sort_impl`, and public `stable_sort(first,last[,comp])`. `__stable_sort_switch` controls the small-sort threshold, with special handling for trivially assignable arithmetic-like types.

## Control Flow
Public `stable_sort` wraps the comparator, obtains a temporary buffer, and calls `__stable_sort_impl`. The recursive sorter uses insertion sort for small ranges, sorts halves, and either merges through temporary storage or performs `inplace_merge` when the buffer is insufficient. Move-construct and move-assign helper paths preserve stability while minimizing copies.

## Dependencies
It depends on comparator wrappers, `inplace_merge`, `sort.h` for insertion-sort support, iterator operations, strict weak ordering checks, iterator traits, temporary buffers, destruction helpers, `unique_ptr`, type traits for trivial assignment, placement new, move utilities, and `pair`.

## Integration Points
The header is part of `<algorithm>` and reuses libc++ sorting internals while offering the stable ordering guarantee. It connects algorithm-policy iterator operations with the memory utilities that own merge buffers.

## Risks
Stability relies on merge tie handling and comparator consistency. Buffer construction/destruction paths must be exception-safe. Performance can degrade when allocation fails and the implementation falls back to repeated in-place merges.

## Test/Build Signals
Build signals are template instantiation for random-access iterators and comparator overloads. Test signals include stable preservation of equal-key order, correct sorting with custom comparators, no leaks under throwing moves, behavior with tiny ranges, and strict weak ordering debug checks.
