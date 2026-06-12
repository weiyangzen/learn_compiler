# Research: sources/gcc/libstdc++-v3/include/parallel/algobase.h

## Purpose
This header implements the parallel-mode counterparts of `stl_algobase.h`-style operations. It focuses on comparison and search primitives that other algorithms build on: `mismatch`, `equal`, `lexicographical_compare`, and `search`.

## Important APIs/data structures
- `mismatch` is provided in sequential-tag, predicate, and public overloads, with `__mismatch_switch` selecting either sequential execution or a random-access parallel path.
- C++14-and-later overloads add two-range `mismatch` and `equal` forms that take both end iterators.
- `equal` is implemented mostly in terms of `mismatch`, reusing the first-difference search to determine whole-range equality.
- `lexicographical_compare` uses `__lexicographical_compare_switch`, with a random-access fast path built on mismatch detection plus an `_EqualFromLess` adapter derived from the less-than predicate.
- `search` has sequential-tag and predicate overloads plus random-access dispatch to `__gnu_parallel::__search_template`.
- The file depends on selector/functor types such as `__gnu_parallel::_EqualTo`, `_Less`, `_EqualFromLess`, and `__mismatch_selector`.

## Control flow
- Each algorithm follows the same pattern: public overload -> iterator-category-sensitive switch -> either sequential STL fallback or parallel helper call.
- `mismatch` parallelization is enabled only for two random-access ranges and uses `__gnu_parallel::__find_template` with `__mismatch_selector()` to locate the first failing predicate match.
- `equal` short-circuits constant evaluation in C++20-capable modes by delegating directly to the standard implementation, then otherwise reduces to a `mismatch` check.
- Two-range `equal` first compares distances in the random-access path; mismatched lengths return `false` before scanning contents.
- `lexicographical_compare` compares ranges by first finding the first unequal position, handling the "shorter prefix" and "first differing element" cases explicitly.
- `search` delegates to `__search_template` only when the haystack length passes the configured threshold; otherwise it routes to the sequential algorithm.

## Dependencies
- `bits/stl_algobase.h` supplies the baseline standard algorithms used for fallback and constant-evaluated execution.
- `parallel/base.h` provides common parallel-mode infrastructure, including `_GLIBCXX_PARALLEL_CONDITION`.
- `parallel/algorithmfwd.h` supplies the declarations this file fulfills.
- `parallel/find.h`, `parallel/find_selectors.h`, and `parallel/search.h` provide the parallel back-end templates and selectors used by mismatch/search implementations.

## Integration points
- `parallel/algo.h` depends on these core operations conceptually; for example its higher-level algorithms use similar selector-based dispatch patterns.
- `equal` and `lexicographical_compare` are foundational building blocks for correctness of many ordered or sequence-comparison operations in parallel mode.
- The file integrates modern language features cautiously by checking `std::is_constant_evaluated()` and deferring to standard library behavior in constexpr contexts.

## Risks
- Random-access-only parallelization means the algorithm family can have materially different performance characteristics depending on iterator category even when semantics are identical.
- `lexicographical_compare` documents a limitation in the parallel path: both value types are expected to work with the less-based equality adapter. Exotic heterogeneous comparison semantics may not behave as expected.
- Because `equal` is implemented through `mismatch`, any bug in mismatch selector logic cascades into multiple visible APIs.
- Threshold-based dispatch via `_Settings::get()` can make performance or even debugging behavior sensitive to runtime/configuration choices outside this file.

## Test/build signals
- Useful validation includes comparing sequential and parallel results for equal-length and unequal-length ranges, early and late mismatches, prefix relationships, and pattern searches.
- C++20 constexpr builds are a distinct signal because the file explicitly changes behavior under `std::is_constant_evaluated()`.
- Successful linkage also confirms that selector and template dependencies from `find.h` and `search.h` still match the signatures expected here.
