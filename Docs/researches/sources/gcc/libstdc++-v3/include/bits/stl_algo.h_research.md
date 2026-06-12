# Research: sources/gcc/libstdc++-v3/include/bits/stl_algo.h

## Purpose

`bits/stl_algo.h` is the main libstdc++ implementation header for the classic `<algorithm>` surface. It is explicitly marked as an internal header, and it supplies both public `std::` algorithms and a large set of `std::__...` helpers that the public wrappers dispatch into. The file covers mutating algorithms, binary-search helpers, permutation utilities, merge/set algorithms, sorting and selection, sampling/shuffling, and iterator-category-specific specializations. A recurring design pattern is that public templates enforce iterator/comparator contracts and then forward to optimized internal routines.

## Important APIs and Data Structures

Public API families implemented here include `find_end`, `is_partitioned`, `partition_point`, `remove`/`remove_if`/`remove_copy` variants, `unique`/`unique_copy`, `reverse`/`reverse_copy`, `rotate`/`rotate_copy`, `partition`/`stable_partition`, `partial_sort`/`partial_sort_copy`, `nth_element`, `sort`, `stable_sort`, `lower_bound`/`upper_bound`/`equal_range`/`binary_search`, `merge`/`inplace_merge`, `includes`, set union/intersection/difference/symmetric difference, `next_permutation`, `prev_permutation`, `is_sorted`/`is_sorted_until`, `minmax`/`minmax_element`, `is_permutation`, `shuffle`, deprecated `random_shuffle`, `search`, `search_n`, and `sample`.

The file’s important internal helpers are the real implementation backbone:

- `__move_median_to_first`, `__unguarded_partition`, and `__unguarded_partition_pivot` implement pivot selection and partitioning for introsort-style algorithms.
- `__search_n_aux`, `__search_n`, and `__find_end` provide iterator-category-specific search paths.
- `__reverse` and `__rotate` each have specialized overloads for forward, bidirectional, and random-access iterators.
- `__partition`, `__stable_partition`, and `__stable_partition_adaptive` implement unstable and stable partitioning, with adaptive buffering where available.
- `__heap_select`, `__partial_sort`, `__insertion_sort`, `__unguarded_insertion_sort`, `__final_insertion_sort`, and `__introsort_loop` form the core of `sort`, `partial_sort`, and selection-style logic.
- `__merge_adaptive`, `__merge_adaptive_resize`, `__merge_without_buffer`, `__inplace_merge`, `__merge_sort_with_buffer`, `__stable_sort_adaptive`, and `__inplace_stable_sort` implement stable merge/sort paths with and without temporary storage.
- `__sample` has separate reservoir-sampling and selection-sampling implementations depending on iterator capabilities.

Key data structures and type machinery used throughout the file are `iterator_traits` (`value_type`, `difference_type`, `iterator_category`), `reverse_iterator`, `pair`, `initializer_list`, `_Temporary_buffer`, and comparator adaptors in `__gnu_cxx::__ops` such as `less`, `equal_to`, and `not1`. Randomized algorithms rely on `uniform_int_distribution` and a caller-supplied uniform random bit generator.

## Control Flow

The dominant control-flow pattern is: public algorithm wrapper -> concept/debug precondition checks -> internal helper chosen by iterator category, comparator form, language mode, or storage availability.

For searching and traversal algorithms, dispatch happens primarily on iterator category. `__search_n_aux` has separate forward-iterator and random-access implementations, and `__find_end` chooses either a repeated forward search or a reverse-iterator-based bidirectional path. `reverse`, `rotate`, and partitioning helpers follow the same specialization model to avoid paying for generic logic when stronger iterator operations exist.

For `sort`, the internal flow is introsort. `__sort` calls `__introsort_loop`, which repeatedly partitions around a median-of-three pivot while the range is above `_S_threshold` (`16`). If recursion depth is exhausted, it falls back to heap-based behavior via `__partial_sort`; once partitions are small enough, `__final_insertion_sort` finishes the range with insertion sort.

For `stable_sort`, the flow is adaptive. `__stable_sort` first decides whether hosted-mode temporary storage is available. With enough buffer, it uses `__stable_sort_adaptive` and merge-sort-style passes through `__merge_sort_with_buffer`; with partial buffer it uses `__stable_sort_adaptive_resize`; with no usable buffer it falls back to recursive `__inplace_stable_sort` and `__merge_without_buffer`. `inplace_merge` follows the same decision tree at the merge step.

For `stable_partition`, the implementation first advances to the first element that fails the predicate, then recursively partitions halves with `__stable_partition_adaptive`, rejoining them with `rotate`. When temporary storage is available, false-predicate elements can be staged into `_Temporary_buffer`; in `consteval` C++26 paths, the file simulates a size-1 buffer instead of depending on hosted allocation.

Randomized algorithms are also split by capabilities. `shuffle` uses a uniform random bit generator; `random_shuffle` remains as a deprecated compatibility path; `sample` selects reservoir sampling when only input iteration is available and a selection-sampling path when forward traversal allows the population size to be known up front.

## Dependencies

The header directly includes:

- `<bits/algorithmfwd.h>` for algorithm declarations and related forward definitions.
- `<bits/stl_algobase.h>` for lower-level iterator, copying, moving, and bound/search primitives such as `__lower_bound`.
- `<bits/stl_heap.h>` for heap primitives used by `partial_sort`, introsort fallback, and selection.
- `<bits/predefined_ops.h>` for comparator adapters in `__gnu_cxx::__ops`.
- `<bits/uniform_int_dist.h>` when `__cplusplus >= 201103L` for `shuffle`/`sample`.
- `<bits/stl_tempbuf.h>` in hosted builds for `_Temporary_buffer`.
- `<cstdlib>` in older/deprecated hosted configurations for `rand`, supporting `random_shuffle`.

Within the file, many algorithms depend on cross-calls to other algorithms implemented here or declared elsewhere in libstdc++ internals, especially `__search`, `__find_if`, `__lower_bound`, `__upper_bound`, `__make_heap`, `__sort_heap`, `__pop_heap`, move helpers such as `_GLIBCXX_MOVE3`, and the debug/concept macros (`__glibcxx_function_requires`, `__glibcxx_requires_valid_range`, `__glibcxx_requires_sorted`, and related predicate variants).

## Integration Points

This header is an internal implementation layer behind the standard `<algorithm>` interface, and its most important integration point is that other library headers include it rather than users including it directly. The public `std::algorithm` API presented to user code is effectively wired to these implementations through the wrappers in this file.

It also integrates with several libstdc++ subsystems:

- Iterator taxonomy drives overload selection through `std::__iterator_category` and `std::__iter_concept_or_category`.
- Debug/concept instrumentation injects compile-time and debug-build contract checking around almost every public entry point.
- Hosted-vs-non-hosted configuration changes availability of buffer-backed stable algorithms and old `rand`-based shuffling support.
- Newer language modes enable additional APIs (`sample`) and constexpr-oriented alternate execution paths guarded by `__glibcxx_constexpr_algorithms`.

## Risks

The file has a large correctness surface because most algorithms assume strict iterator and comparator contracts but only enforce them through macros and template constraints. Non-transitive comparators, invalid iterator ranges, or violating sorted/partitioned preconditions can produce undefined behavior or subtly wrong results.

Performance and behavior are configuration-sensitive. Stable algorithms can take very different paths depending on `_Temporary_buffer` availability, so hosted vs freestanding builds, allocation success, and `consteval` execution can change complexity and data movement characteristics. That matters for compiler research because the same API can instantiate into materially different code paths.

Several helpers are intentionally “unguarded” for speed (`__unguarded_linear_insert`, `__unguarded_partition`), which means their callers must establish the sentinel-style preconditions exactly. Bugs in those caller invariants would be severe. The file also mixes old compatibility code (`random_shuffle`, `rand`) with newer generator-based facilities, increasing maintenance complexity across language modes.

Finally, this is an internal header with many `std::__...` symbols and version/configuration macros. Any code depending on those internals directly would be tightly coupled to libstdc++ implementation details rather than the standard API contract.

## Test/Build Signals

The file is header-only template code, so its primary build signal is successful instantiation across many iterator/comparator combinations rather than linkage of a standalone object. It contains strong evidence of multi-mode support:

- `#if __cplusplus >= 201103L` and `#if __cplusplus >= 201402L` gate newer random/distribution and sampling facilities.
- `_GLIBCXX_HOSTED` gates buffer-backed paths and deprecated `rand` support.
- `__glibcxx_constexpr_algorithms >= 202306L` adds dedicated C++26 `consteval` branches for `stable_partition`, `inplace_merge`, and `stable_sort`.
- `_GLIBCXX14_DEPRECATED_SUGGEST("std::shuffle")` marks `random_shuffle` as a compatibility-only path.
- The public wrappers are covered with concept and debug requirement macros, which act as compile-time or debug-build tripwires for invalid iterator categories, invalid ranges, unsorted inputs, or bad predicate usage.

There are no direct tests in this file, but the amount of conditional compilation and category-specific specialization implies that any meaningful validation must exercise multiple standard versions, hosted/freestanding configurations, debug checks, random-access vs forward/bidirectional iterators, and both allocation-success and allocation-fallback paths for stable algorithms.
