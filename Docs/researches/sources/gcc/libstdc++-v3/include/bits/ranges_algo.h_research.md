# Research: sources/gcc/libstdc++-v3/include/bits/ranges_algo.h

## Purpose

`ranges_algo.h` is the main implementation header for libstdc++'s ranges-aware algorithm suite. It defines the bulk of `std::ranges` algorithms across searching, counting, transformation, mutation, permutation, sorting, heaps, partitioning, set operations, min/max, lexicographical comparison, folds, and shift operations. The file is the central algorithm layer built on top of `ranges_base.h`, `ranges_algobase.h`, and `ranges_cmp.h`.

## Important APIs and Data Structures

- Adapter helpers in `ranges::__detail`:
  - `__by_ref_or_value_fn`
  - `_Comp_proj` and `_Pred_proj`
  - `__make_comp_proj` and `__make_pred_proj`
- Result types used throughout:
  - `in_fun_result`
  - `copy_if_result`
  - many `in_out_result`/`subrange`/borrowed-subrange-based results inherited from other range headers
  - `min_max_result`, `minmax_result`
  - `in_found_result`
  - fold result wrappers such as `in_value_result`
- Representative algorithm families implemented here:
  - Predicates/visitation: `all_of`, `any_of`, `none_of`, `for_each`, `for_each_n`
  - Search/count: `find_first_of`, `count`, `count_if`, `search_n`, `find_end`, `is_permutation`, `contains`, `contains_subrange`, `find_last*`
  - Copy/transform/mutation: `copy_if`, `swap_ranges`, `transform`, `replace*`, `generate*`, `remove*`, `unique*`, `reverse*`, `rotate*`
  - Sampling/reordering: `sample`, `shuffle`
  - Heap algorithms: `push_heap`, `pop_heap`, `make_heap`, `sort_heap`, `is_heap_until`, `is_heap`
  - Ordering/search: `sort`, `stable_sort`, `partial_sort`, `partial_sort_copy`, `nth_element`, `lower_bound`, `upper_bound`, `equal_range`, `binary_search`
  - Partitioning/merging/set algorithms: `partition*`, `merge`, `inplace_merge`, `includes`, `set_union`, `set_intersection`, `set_difference`, `set_symmetric_difference`
  - Value-selection/comparison: `max`, `clamp`, `minmax`, `min_element`, `max_element`, `minmax_element`, `lexicographical_compare`
  - Permutations and folds: `next_permutation`, `prev_permutation`, `fold_left*`, `fold_right*`
  - Shift operations: legacy `std::shift_left/right` and C++23 `ranges::shift_left/right`

## Control Flow

The file follows a consistent CPO pattern: each public algorithm is a stateless function-object struct with iterator/sentinel and range overloads, usually forwarding the range overload to the iterator form.

Several internal execution patterns stand out:

- Projection/comparator normalization:
  - `_Comp_proj` and `_Pred_proj` precompose a comparator/predicate with a projection so algorithms can call a single callable in inner loops without re-spelling `std::__invoke` trees everywhere.
- Search algorithms:
  - `search_n` has a random-access sized fast path that jumps ahead by the remaining count and backtracks, and a generic forward path that repeatedly probes candidate runs.
  - `starts_with` and `ends_with` specialize based on size knowledge and iterator category; `ends_with` can reverse the comparison for bidirectional iterators or scan to compute suffix alignment for forward-only cases.
  - `find_end` uses reverse-search when both ranges are bidirectional, otherwise repeats forward `search` calls and retains the last match.
- Reordering and sorting:
  - Heap algorithms use classic sift-up/sift-down helpers (`__push_heap`, `__adjust_heap`, `__pop_heap`).
  - `sort` is introsort: median-of-three pivoting, unguarded partitioning, recursion depth limit based on bit width, heap fallback on worst-case depth, and final insertion sort cleanup for small partitions.
  - `stable_sort` chooses among adaptive buffered merge sort, resized-buffer adaptive sort, and in-place stable sort depending on hosted mode, constexpr context, and temporary-buffer availability.
  - `nth_element` uses introselect with heap fallback.
- Comparison/value algorithms:
  - `minmax` and `minmax_element` process pairs to bound comparisons at roughly `3N/2`.
  - `lexicographical_compare` unwraps normal iterators and uses a `memcmp` fast path for ordered trivial bytewise-comparable sequences.
- Fold algorithms:
  - `fold_left_with_iter` and friends build accumulator types from `invoke_result_t`, returning optional results for first/last variants when the range may be empty.
- Shift operations:
  - `shift_right` has separate bidirectional and forward-only strategies; the forward-only implementation uses staged swaps/moves to avoid clobbering elements before they are relocated.

## Dependencies

- Includes `<bit>`, optionally `<optional>`, `bits/ranges_algobase.h`, `bits/ranges_util.h`, and `bits/uniform_int_dist.h`.
- Pulls in most of its semantic contracts from range concepts, iterator categories, comparator/projection machinery, and result wrappers defined in the lower-level range headers.
- Feature exposure is controlled by multiple libstdc++ macros, including gates for starts/ends-with, contains, folds, and C++23 range shift algorithms.

## Integration Points

- This header is the primary implementation backend for `<algorithm>` in ranges mode.
- It depends directly on:
  - `ranges_base.h` for concepts, access CPOs, `subrange`, `borrowed_iterator_t`, and iterator movement
  - `ranges_algobase.h` for `equal`, copy/move/fill primitives, and shared result types
  - `ranges_cmp.h` for `identity`, `less`, `equal_to`, and related default callables
- `ranges_uninitialized.h` does not include this header directly, but it reuses algorithms defined here transitively through `ranges_algobase.h` and fill/copy primitives.
- Many algorithms cross-call each other internally, e.g. `stable_sort` to merge helpers, `partial_sort` to heap algorithms, `binary_search` to `lower_bound`, `contains` to `find`, `find_end` to `search`, and `next_permutation` to `reverse`.

## Risks

- This header is large and highly interconnected. A bug in a low-level helper like `_Comp_proj`, heap maintenance, partitioning, or merge adaptation can affect many algorithm families.
- Multiple fast paths depend on exact iterator-category and trait checks. Incorrect eligibility can create semantic errors, not just performance regressions.
- The file mixes hosted-only buffer strategies, constexpr-only fallbacks, and feature-macro-gated APIs, so behavior can differ materially across build configurations and language modes.
- Some implementations include TODOs or workaround comments, such as an ICE avoidance in `partial_sort_copy`, which signals historically fragile compiler/library interactions.

## Test and Build Signals

- Internal-header comment says it is not intended for direct use and is re-exported through `<algorithm>`.
- The file is only active in C++20-or-later configurations and expands further under C++23/C++26 feature macros.
- Heavy use of `requires`, `constexpr`, `consteval`, `optional`, `subrange`, and `borrowed_*` result forms indicates strong compile-time conformance coverage is needed alongside runtime algorithm tests.
- Presence of defect-resolution notes, complexity-oriented comments, debug assertions, and specialized constexpr/hosted branches suggests the relevant test surface includes standard-behavior regressions, iterator-category matrix tests, and constant-evaluation builds.

