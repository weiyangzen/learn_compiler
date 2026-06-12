# Research: sources/llvm-project/libcxx/test/std/algorithms/alg.sorting/alg.sort/is.sorted/ranges.is_sorted_until.pass.cpp

## Purpose
This C++20 ranges test validates `std::ranges::is_sorted_until` for iterator/sentinel and range overloads. It verifies constraint participation, returned iterator position, comparator and projection behavior, and `std::ranges::dangling` for temporary ranges.

## Important APIs/data structures
Important APIs are `std::ranges::is_sorted_until(first, last, comp, proj)` and the range overload returning `borrowed_iterator_t<R>`. The test defines `HasIsSortedUntilIt`, `HasIsSortedUntilR`, and `test_iterators<Iter, Sent>`, using `base()` from test iterator support to compare wrapped iterators to raw pointers.

## Control flow
The file first uses `static_assert` concepts to accept valid forward ranges and reject invalid iterators, sentinels, and element types without a comparator. Runtime/constexpr tests call both overloads on arrays where the break occurs late, at the second element, or never, plus descending comparator, empty, and singleton cases. `test` expands iterator coverage and validates member projections and dangling return type.

## Dependencies
Depends on ranges and concepts headers, standard algorithm/assert/array/functional headers, and libc++ `almost_satisfies_types.h` plus `test_iterators.h`. It is disabled for pre-C++20 modes.

## Integration points
It integrates with the ranges sorting tests as the positional counterpart to `ranges.is_sorted.pass.cpp`. It is especially important for algorithms that forward through `is_sorted_until` internally or share borrowed-range return machinery.

## Risks
Risks include off-by-one returns at the first disorder, returning the sentinel instead of the iterator type, overconstrained borrowed handling, or failing to unwrap test iterators correctly. The test does not examine very long ranges or comparator side effects.

## Test/build signals
Pass signals are successful concept `static_assert`s, all runtime assertions, and `static_assert(test())`.
