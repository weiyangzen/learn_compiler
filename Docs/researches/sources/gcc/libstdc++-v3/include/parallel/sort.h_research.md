# Research: sources/gcc/libstdc++-v3/include/parallel/sort.h

## Purpose
This header is the algorithm-selection layer for parallel sorting. It does not implement the full sorting algorithms itself; instead it dispatches to mergesort, unbalanced quicksort, balanced quicksort, or sequential sort depending on tags and settings.

## Important APIs/Data Structures
- Family of overloaded `__parallel_sort<__stable>(...)` functions specialized by tag type:
  - `multiway_mergesort_tag`
  - `multiway_mergesort_exact_tag`
  - `multiway_mergesort_sampling_tag`
  - `quicksort_tag`
  - `balanced_quicksort_tag`
  - `default_parallel_tag`
  - `parallel_tag`
- Uses `_Settings::sort_algorithm` and `_Settings::sort_splitting`.

## Control Flow
1. Tag-specific overloads dispatch directly to the corresponding implementation.
2. Mergesort tags choose exact or sampling split behavior.
3. Quicksort tags assert non-stable mode and call the quicksort backends.
4. `default_parallel_tag` aliases to exact multiway mergesort.
5. Generic `parallel_tag` inspects run-time settings and selects the active backend, with sequential sort as the final fallback.

## Dependencies
- `parallel/basic_iterator.h`, `parallel/features.h`, and `parallel/parallel.h`.
- Conditionally includes backend headers such as `multiway_mergesort.h`, `quicksort.h`, and `balanced_quicksort.h`.
- Optional `parallel/checkers.h` inclusion under assertion builds.

## Integration Points
- This file is the bridge between compile-time tags in `tags.h` and concrete backends.
- Higher-level algorithm overloads for `std::sort` and `std::stable_sort` in parallel mode depend on this dispatcher.
- Runtime behavior is coordinated through `_Settings`.

## Risks
- Feature-macro combinations can remove some backends entirely, making behavior configuration-dependent.
- Stable sorting requests silently constrain the available algorithm choices.
- Divergence between tag-based and settings-based dispatch paths could create inconsistent behavior.

## Test/Build Signals
- Conditional includes signal that backend availability is compile-time configurable.
- Assertion checks ensure quicksort variants are not used for stable sorts.
- Good coverage would exercise every tag overload and every `_Settings::sort_algorithm` branch under enabled feature combinations.
