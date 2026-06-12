# Research: sources/llvm-project/libcxx/include/__algorithm/stable_sort.h

## Purpose
Implements `std::stable_sort`, providing a stable merge-sort-based ordering algorithm with temporary-buffer acceleration and specialized radix-sort opportunities for supported arithmetic cases.

## Important APIs/Data Structures
Key APIs/data structures include `__insertion_sort_move`, `__merge_move_construct`, `__merge_move_assign`, recursive `__stable_sort_move`, `__stable_sort`, `__stable_sort_switch`, radix bound helpers, `__stable_sort_impl`, and public `stable_sort`. It uses random-access iterators, temporary buffers, destruct guards, comparator references, and pair buffer descriptors.

## Control Flow
The public wrapper allocates a temporary buffer for sufficiently large ranges and calls recursive `__stable_sort`. Tiny ranges use direct swaps or insertion sort. With enough buffer, halves are sorted into temporary storage and merged back. Without enough buffer, halves are sorted in place and combined with `inplace_merge`. For selected value types and sizes, radix sort can be used when buffer and evaluation mode allow it.

## Dependencies
Depends on comp helpers, comp_ref_type, insertion sort, inplace_merge, iterator operations, less, radix_sort, sort, temporary buffer allocation, construction/destruction helpers, type traits, move, and pair.

## Integration Points
Provides the stable sorting surface for `<algorithm>` and reuses both `sort` for small or helper cases and `inplace_merge` for buffer-limited merging. It shares debug strict-weak-ordering validation with `sort`.

## Risks
Exception safety for constructed buffer elements is critical. Stability must survive all merge paths and radix optimization gating. Constant-evaluation handling and temporary buffer size decisions can change behavior or compile support.

## Test/Build Signals
Tests should cover stability with equal keys, move-only or throwing values, buffer/no-buffer paths, constexpr where supported, comparator debug checks, radix-eligible scalar types, and large random ranges.
