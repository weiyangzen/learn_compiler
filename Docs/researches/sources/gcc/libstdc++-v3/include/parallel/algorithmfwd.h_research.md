# Research: sources/gcc/libstdc++-v3/include/parallel/algorithmfwd.h

## Purpose
This header is the declaration hub for GNU parallel-mode algorithm overloads in libstdc++. It lists the public algorithm entry points and their internal dispatch helpers without providing implementations, allowing other parallel headers to share a consistent API surface and overload set.

## Important APIs/data structures
- The file declares parallel-mode overload families for many standard-style algorithms in `std::__parallel`, including `adjacent_find`, `count`, `count_if`, `equal`, `find`, `find_if`, `find_first_of`, `for_each`, `generate`, `generate_n`, `lexicographical_compare`, `mismatch`, `search`, `search_n`, `transform`, `replace`, `replace_if`, `max_element`, `merge`, `min_element`, `nth_element`, `partial_sort`, `partition`, `random_shuffle`, `set_union`, `set_intersection`, `set_symmetric_difference`, `set_difference`, `sort`, `stable_sort`, and `unique_copy`.
- Many algorithms are declared in three layers: a public overload, a `sequential_tag` fallback overload, and a `__..._switch` helper that dispatches based on iterator category and sometimes explicit `_Parallelism`.
- The declarations reference GNU parallel tag types such as `sequential_tag`, `parallel_tag`, `default_parallel_tag`, and algorithm-specific sort tags indirectly through `_Parallelism` or direct overloads.
- The header itself defines no classes beyond what it imports, but it establishes the naming and signatures that `parallel/algo.h` and `parallel/algobase.h` must implement.

## Control flow
There is no runtime logic here; the file defines the compile-time call graph shape:
- Public algorithms generally route to internal `__..._switch` functions.
- Switch helpers are declared with iterator-category-specific overloads, so implementation headers can select parallel code only for suitable random-access ranges and fall back otherwise.
- Some declarations expose an explicit `_Parallelism` parameter to let callers choose the strategy tag instead of relying on defaults.
- Language-version gates appear where needed, such as the forwarding-reference form of `random_shuffle`'s RNG parameter in C++11+ and newer constexpr-compatible declarations.

## Dependencies
- `parallel/tags.h` provides the parallel/sequential strategy tags referenced throughout the declarations.
- `parallel/settings.h` provides the settings infrastructure and related parallel-mode types used by implementations that include this header.
- Standard iterator category names are assumed to be available through transitive includes in implementation headers.

## Integration points
- `parallel/algo.h` implements most of the declarations in this header.
- `parallel/algobase.h` implements the `algobase`-style subset declared here, particularly `equal`, `mismatch`, `lexicographical_compare`, and `search`.
- Other parallel headers such as `find.h`, `merge.h`, `sort.h`, `partition.h`, and selector/reduction helpers provide the back-end kernels that the declared switch functions eventually call.
- This header gives downstream code a single place to include when it needs declarations before seeing full implementations.

## Risks
- Because this file is only declarations, any signature drift between it and implementation headers will cause ODR or compile failures that can be difficult to diagnose if introduced piecemeal.
- The overload surface is wide and version-sensitive, so small inconsistencies in iterator-category overloads or `_Parallelism` defaults can silently change dispatch behavior.
- The namespace `std::__parallel` and GNU tag types are extension-only interfaces, not portable standard APIs.

## Test/build signals
- The strongest signal is successful compilation of implementation headers against these declarations; mismatched return types or missing overloads would fail immediately.
- Integration tests should instantiate representative algorithms with input, forward, and random-access iterators to confirm the declared dispatch surface is complete.
- Since the file has no definitions, runtime validation is indirect and comes from the behavior of the implementing headers.
