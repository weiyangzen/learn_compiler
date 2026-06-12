# Research: sources/llvm-project/libcxx/include/__cxx03/__algorithm/sort.h

## Purpose
`sort.h` implements libc++'s C++03 `std::sort` entry points and the internal introsort machinery used by random-access sorting. It combines small-sort networks, insertion sort, quicksort-style partitioning, heap-sort fallback, optional bitset partitioning, debug randomization, and strict-weak-ordering validation.

## Important APIs/Data Structures
Important internal APIs include `__sort3`, `__sort4`, `__sort5`, branchless variants, `__selection_sort`, `__insertion_sort`, `__insertion_sort_incomplete`, `__bitset_partition`, `__partition_with_equals_on_right`, `__partition_with_equals_on_left`, `__introsort`, `__log2i`, `__sort`, and public `sort(first,last[,comp])`. `__use_branchless_sort` selects arithmetic/simple-comparator fast paths, and `__block_size` controls bitset partition blocks.

## Control Flow
Public `sort` wraps the comparator, randomizes the input range in debug modes, unwraps iterators, computes an introsort depth limit from `log2(n)`, and dispatches to `__introsort`. The core loop handles sizes 0 through 5 directly, uses insertion sort below the small-limit threshold, falls back to `partial_sort` when depth is exhausted, chooses a pivot, partitions, tries incomplete insertion sort on nearly sorted partitions, and recursively sorts the smaller/remaining partitions.

## Dependencies
The header depends on comparator helpers, iterator operations, `iter_swap`, `min_element`, `partial_sort`, iterator unwrapping, bit helpers `blsr/countl/countr`, debug randomization and strict ordering checks, type traits, move/pair utilities, and arithmetic limits.

## Integration Points
It is included by `<algorithm>` and by other sorting algorithms such as `stable_sort`. The extern-template declarations tie common pointer/value specializations to the libc++ dylib ABI, while `_ClassicAlgPolicy` and `_IterOps` let the same core participate in libc++ algorithm-policy dispatch.

## Risks
Comparator contract violations can make partition scans unsafe, so debug checks are important. The bitset partition path is pointer/arithmetic-sensitive and must preserve iterator validity and pivot placement. Depth-limit, equal-element handling, and debug randomization all affect worst-case behavior and observable unspecified ordering.

## Test/Build Signals
Build signals are successful header inclusion, extern-template linkage, and instantiation for random-access iterators and custom comparators. Test signals include sorted output, strict weak ordering diagnostics in debug mode, no quadratic behavior on adversarial inputs, correct handling of equal-heavy ranges, and constexpr/is_constant_evaluated guarded paths compiling where expected.
