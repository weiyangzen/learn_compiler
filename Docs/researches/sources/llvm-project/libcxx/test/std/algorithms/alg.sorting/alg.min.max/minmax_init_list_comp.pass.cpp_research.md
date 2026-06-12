# Research: sources/llvm-project/libcxx/test/std/algorithms/alg.sorting/alg.min.max/minmax_init_list_comp.pass.cpp

## Purpose
Tests `std::minmax(initializer_list<T>, comp)` with `std::greater<int>` and checks comparison-count complexity for equal elements.

## Important APIs/Data Structures
Uses `std::minmax`, `std::greater<int>`, function comparator `all_equal`, `binary_counting_predicate`, `std::ref`, and `std::pair<int,int>`.

## Control Flow
Permutation tests expect `{3,1}` under `greater`. An all-equal comparator verifies first and last element tie behavior. Counting predicates assert at most `(3 * size) / 2` comparisons for lists of sizes 1 through 12 and a size-12 mixed duplicate case with a bound of 18.

## Dependencies
Includes `<functional>`, `test_macros.h`, and `counting_predicates.h`.

## Integration Points
Validates comparator-aware initializer-list minmax semantics, tie rules, and standard complexity guarantees.

## Risks
Comparison-count assertions are sensitive to implementation strategy, though they encode standard upper bounds. The `all_equal` comparator intentionally violates useful ordering distinctions to test ties.

## Test/Build Signals
Unsupported in C++03; runtime assertions and C++14+ constexpr checks for representative `greater` cases.
