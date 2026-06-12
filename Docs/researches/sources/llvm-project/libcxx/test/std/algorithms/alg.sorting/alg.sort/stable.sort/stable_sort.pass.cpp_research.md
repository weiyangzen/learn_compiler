# Research: sources/llvm-project/libcxx/test/std/algorithms/alg.sorting/alg.sort/stable.sort/stable_sort.pass.cpp

## Purpose
This comprehensive legacy test verifies `std::stable_sort` without a comparator. It stresses exhaustive small permutations, many larger input patterns, no-allocation fallback, floating-point special values, enum ordering, and C++26 constexpr behavior.

## Important APIs/data structures
Important helpers include `test_sort_exhaustive`, `generate_sawtooth`, `test_sort_patterns`, `test_floating_special_values`, and `test_enum`. The main API is `std::stable_sort(first, last)`, with allocation failure injected through `count_new.h`.

## Control flow
`test<T, TestExhaustive>` starts with a null range, exhaustively tests small sizes, then applies sawtooth, random, sorted, reverse-sorted, swapped-half, and reverse-swapped patterns across many sizes. It conditionally checks behavior when temporary memory allocation fails. Additional functions sort floating values including signed zeros and infinities, and enum values with reversed `operator<` semantics. `main` selects exhaustive integer testing and broader pattern testing for floating types.

## Dependencies
Depends on `<algorithm>`, `<cassert>`, `<iterator>`, `<limits>`, `<random>`, `<type_traits>`, `<vector>`, `count_new.h`, and `test_macros.h`. Lit adds high constexpr step/operation limits for capable compilers.

## Integration points
This is the primary stress/regression test for libc++'s sequential stable-sort implementation, including optimized arithmetic paths and fallback behavior when extra memory is unavailable.

## Risks
The test is heavy and can expose compile-time evaluation limits. Random pattern coverage is skipped during constant evaluation. Allocation-failure behavior is only checked when exceptions are enabled and runtime evaluation is active.

## Test/build signals
Signals include runtime assertions, successful operation under injected allocation failure, floating/enum checks, and C++26 `static_assert` paths controlled by macros and lit compile flags.
