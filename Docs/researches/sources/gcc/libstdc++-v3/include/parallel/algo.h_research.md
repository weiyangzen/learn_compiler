# Research: sources/gcc/libstdc++-v3/include/parallel/algo.h

## Purpose
This header implements the bulk of GNU libstdc++ parallel-mode algorithm overloads corresponding to `stl_algo.h`. Its role is mostly dispatch: it exposes standard-style algorithm entry points, checks iterator categories and workload thresholds, and routes work either to sequential STL fallbacks or to specialized parallel back-end templates.

## Important APIs/data structures
- Public algorithm families implemented here include `for_each`, `find`, `find_if`, `find_first_of`, `unique_copy`, set operations, `adjacent_find`, `count`, `count_if`, `search`, `search_n`, unary and binary `transform`, `replace`, `replace_if`, `generate`, `generate_n`, `random_shuffle`, `partition`, `sort`, `stable_sort`, `merge`, `nth_element`, `partial_sort`, `max_element`, and `min_element`.
- Most families have a common three-part structure: a sequential-tag overload, one or more internal `__..._switch` overloads keyed by iterator category and sometimes `_Parallelism`, and the public wrapper that chooses the switch path.
- Back-end coordination relies on a large selector/reduction ecosystem from other parallel headers: `__for_each_selector`, `__find_if_selector`, `__adjacent_find_selector`, `__count_selector`, `__count_if_selector`, `__transform1_selector`, `__transform2_selector`, `__replace_if_selector`, `__generate_selector`, `__identity_selector`, reduction functors for min/max, and algorithm-specific kernels like `__parallel_sort`, `__parallel_merge_advance`, `__parallel_partition`, `__parallel_nth_element`, and set-operation helpers.
- `_Settings::get()` provides per-algorithm minimal-size thresholds such as `for_each_minimal_n`, `count_minimal_n`, `search_minimal_n`, `transform_minimal_n`, `sort_minimal_n`, and others.

## Control flow
- The dominant pattern is thresholded dispatch: random-access iterators plus a large-enough range and, where relevant, a parallel-enabled `_Parallelism` tag trigger a parallel kernel; otherwise the code falls back to the corresponding standard algorithm.
- Many elementwise algorithms (`for_each`, `count`, `count_if`, `transform`, `replace_if`, `generate`, `max_element`, `min_element`) funnel through `__for_each_template_random_access`, changing only the selector and reduction objects.
- Search-style algorithms (`find`, `find_if`, `find_first_of`, `adjacent_find`, `search`, `search_n`) typically use `__find_template` or `__search_template` with selectors or synthetic sequences such as `_PseudoSequence`.
- Set operations and `merge` require all participating iterators, including outputs, to be random-access before the parallel path is available.
- Sorting operations expose several parallel strategy tags. `sort` and `stable_sort` both guard on `sort_minimal_n` and then call `__parallel_sort<false>` or `__parallel_sort<true>` depending on stability.
- Some nominally parallel entry points are not truly parallelized yet: `replace` and `generate_n` explicitly route random-access cases back to the sequential implementation with `XXX parallel version is where?` comments.

## Dependencies
- `parallel/algorithmfwd.h` provides the declarations and shared overload surface.
- Standard algorithm headers `bits/stl_algobase.h` and `bits/stl_algo.h` provide the sequential fallbacks.
- A broad set of GNU parallel support headers supply kernels and helpers: `parallel/iterator.h`, `parallel/base.h`, `parallel/sort.h`, `parallel/workstealing.h`, `parallel/par_loop.h`, `parallel/omp_loop.h`, `parallel/omp_loop_static.h`, `parallel/for_each_selectors.h`, `parallel/for_each.h`, `parallel/find.h`, `parallel/find_selectors.h`, `parallel/search.h`, `parallel/random_shuffle.h`, `parallel/partition.h`, `parallel/merge.h`, `parallel/unique_copy.h`, and `parallel/set_operations.h`.

## Integration points
- This header is the main user-facing implementation layer for parallel-mode STL algorithms in `std::__parallel`.
- It depends on `parallel/settings.h` indirectly through the forward declarations and uses those runtime-configurable thresholds to decide whether to parallelize.
- Its selector-based kernels integrate tightly with OpenMP/work-stealing infrastructure and with algorithm-specific parallel back ends defined in sibling headers.
- It also re-exports a few standard algorithms directly in C++17 mode with `using _GLIBCXX_STD_A::for_each_n;` and `using _GLIBCXX_STD_A::sample;`, showing that not every algorithm gets a custom parallel implementation here.

## Risks
- Behavior is semantically aligned with the sequential STL, but performance and scheduling depend heavily on thresholds, iterator categories, and selected parallel tags.
- Several overloads parallelize only for random-access iterators and sometimes only for random-access outputs as well, so a small type change can silently disable parallel execution.
- `replace` and `generate_n` advertise parallel entry points without actual parallel kernels, which could mislead maintainers or callers profiling the code.
- The dispatch layer is wide and repetitive; a signature or threshold bug in one overload family can be hard to notice because neighboring algorithms look structurally similar.
- `random_shuffle` remains present as a legacy API and wraps `rand()` by default, so determinism and quality depend on caller-supplied RNG and build mode.

## Test/build signals
- Useful coverage includes correctness parity between sequential and parallel dispatch for each algorithm family, especially boundary conditions just below and above the configured minimal sizes.
- Random-access versus non-random-access iterator tests are important because many overloads intentionally change code path based on iterator category.
- Performance-oriented tests or benchmarks are relevant here because the file's primary value is dispatching to the right kernel at the right scale.
- Compilation and linkage also validate a large transitive dependency surface; missing selector types or kernel signatures will fail quickly in this header.
