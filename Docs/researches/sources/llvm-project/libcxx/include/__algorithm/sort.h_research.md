# Research: sources/llvm-project/libcxx/include/__algorithm/sort.h

## Purpose
Implements `std::sort` and the main libc++ introsort machinery, including small sort networks, insertion sort, partitioning, heap-sort fallback, and dispatch to ABI-provided specializations for common scalar pointer types.

## Important APIs/Data Structures
Important APIs/data structures include `__use_branchless_sort`, `__sort3`/`__sort4`/`__sort5`, guarded and unguarded insertion sorts, bitset partition helpers, `__introsort`, ABI-declared `__sort`, `__sort_dispatch`, `__sort_impl`, and public `sort`. It uses bitsets, iterator difference arithmetic, comparator reference wrappers, unwrapped contiguous iterators, and debug randomization/check helpers.

## Control Flow
`sort` calls `__sort_impl`, which randomizes in debug mode, unwraps iterators, and either uses `partial_sort` during constant evaluation or dispatches to runtime sort. Generic dispatch computes a depth limit and runs introsort. Introsort handles tiny ranges with networks/insertion sort, chooses median-of-three or Tukey ninther pivots, partitions with either bitset or scalar logic, recurses on the left partition, tail-recurses on the right, and falls back to heap sorting when depth is exhausted.

## Dependencies
Depends on comparator helpers, iter_swap, iterator operations, min_element, partial_sort, unwrap_iter, assertions, bit operations, debug randomization and strict ordering checks, functional operations, many type traits, move, pair, and integer headers.

## Integration Points
This is the core `<algorithm>` sort implementation and an ABI boundary through extern template `__sort` specializations for scalar pointer ranges. It also feeds `stable_sort` as a small-range helper and uses libc++ debug facilities to detect invalid comparators.

## Risks
Partition bounds and strict-weak-order assumptions are high risk. The bitset path depends on branchless comparator eligibility and exact mask arithmetic. ABI-specialized dispatch must remain stable, and constant-evaluation fallback must preserve constexpr constraints.

## Test/Build Signals
Signals include libc++ sort tests for random, sorted, reverse, duplicate-heavy and adversarial inputs; custom comparators; debug comparator assertions; constexpr sorting; ABI build tests for extern templates; and sanitizer runs for partition bounds.
