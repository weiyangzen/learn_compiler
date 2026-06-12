# Research: sources/llvm-project/libcxx/test/std/algorithms/alg.modifying.operations/alg.remove/ranges_remove_copy_if.pass.cpp

## Purpose
C++20 ranges conformance test for `std::ranges::remove_copy_if`, covering predicate constraints, projections, output iterator support, result type, and exact copied output.

## Important APIs/Data Structures
`std::ranges::remove_copy_if`, `std::ranges::remove_copy_if_result`, `AlwaysTrue`, counting predicate/projection utilities, concept probes, iterator wrappers, and sentinel wrapper templates.

## Control Flow
Compile-time concept checks cover invalid input, sentinel, output, and predicate shapes. Test helpers run iterator/sentinel and range overloads over arrays, compare the output prefix to expected retained elements, and verify result iterator positions. Additional tests count predicate/projection invocations and cover custom data/predicate types.

## Dependencies
Uses `<algorithm>`, `<array>`, `<concepts>`, `<functional>`, `<ranges>`, `<type_traits>`, `<utility>`, `almost_satisfies_types.h`, `counting_predicates.h`, `counting_projection.h`, and `test_iterators.h`. It is C++20-only.

## Integration Points
Predicate-based copy-remove coverage for libc++ ranges algorithms, complementing both classic `remove_copy_if` and ranges `remove_if` tests.

## Risks
Likely regressions include copying elements that should be removed, losing kept order, wrong result aliases, too many predicate/projection calls, or accepting non-writable outputs.

## Test/Build Signals
`static_assert` concept and result checks plus runtime/constexpr assertions, including `static_assert(test())`, provide validation.
