# Research: sources/llvm-project/libcxx/test/std/algorithms/alg.modifying.operations/alg.replace/ranges.replace_if.pass.cpp

## Purpose
C++20 ranges conformance test for `std::ranges::replace_if`, checking predicate-based mutation, constraints, projections, and dangling behavior.

## Important APIs/Data Structures
`std::ranges::replace_if`, `FalsePredicate`, concept probes, pointer-to-member predicates/projections, custom `S` types, iterator wrappers, and `std::same_as<Iter>` return assertions.

## Control Flow
Static assertions cover invalid input ranges, sentinels, indirect predicates, and non-writable values. Helpers apply predicates to replace elements in arrays through iterator and range overloads, then compare full results. Additional tests exercise member predicates, projection lambdas, and temporary range returns.

## Dependencies
Uses `<algorithm>`, `<array>`, `<ranges>`, assertions, `almost_satisfies_types.h`, and `test_iterators.h`; C++20-only.

## Integration Points
Predicate-based ranges replace coverage, complementing `ranges.replace.pass.cpp` and replace-copy-if tests.

## Risks
Risks include predicate/projection invoked on the wrong value, accepting invalid overloads, returning wrong iterator, or mutating non-matching elements.

## Test/Build Signals
Compile-time concept checks and runtime/constexpr assertions, with `static_assert(test())`, provide validation.
