# Research: sources/llvm-project/libcxx/test/std/algorithms/alg.sorting/alg.three.way/lexicographical_compare_three_way_comp.pass.cpp

## Purpose
This C++20 test validates `std::lexicographical_compare_three_way` with an explicit comparator. It checks comparator invocation, category propagation, constraint shape, comparator complexity, proxy iterators, and constexpr behavior.

## Important APIs/data structures
Key comparators are `compare_last_digit_strong`, `compare_last_digit_weak`, `compare_last_digit_partial`, and `compare_int_result`. The `has_lexicographical_compare` concept checks overload availability. The main API is `std::lexicographical_compare_three_way(..., comp)`.

## Control flow
Compile-time checks accept valid category-returning comparators, reject a non-invocable comparator, and note that wrong return types are only rejected when invoked. The iterator matrix uses last-digit comparison to validate ordinary lexicographical outcomes and comparator-specific equality. Category tests cover weak, partial, length-only, and unordered results. The invocation-count test ensures empty ranges avoid calls and non-empty ranges stay within expected limits, with hardening-mode adjustment.

## Dependencies
Depends on `<algorithm>`, `<array>`, `<cassert>`, `<compare>`, `<concepts>`, `<limits>`, `<vector>`, `test_iterators.h`, and `test_macros.h`. It is C++20-only.

## Integration points
This is the custom-comparator companion to the default three-way lexicographical test and verifies that libc++ uses the supplied comparator for both element comparison and result type deduction.

## Risks
A notable risk is that invalid return types can appear SFINAE-valid until actual invocation, which is why the separate `.verify.cpp` file checks diagnostics. Hardening mode can increase comparator calls, so the assertion is conditional.

## Test/build signals
Runtime assertions and `static_assert(test())` are the positive signals; compile-only concept checks guard overload participation.
