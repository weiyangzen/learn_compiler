# Research: sources/llvm-project/libcxx/test/std/utilities/variant/variant.visit/visit_return_type.pass.cpp

## Purpose
Tests non-member `std::visit<R>` explicit return-type overloads introduced after C++17, for both `void` and non-void return types.

## Important APIs/Data Structures
Uses `std::visit<R>`, `std::variant`, `ForwardingCallObject`, `ReturnFirst`, `ReturnArity`, `MakeEmptyT`, derived variant classes, and SFINAE probes for valid explicit-return visitation.

## Control Flow
Templated helpers run forwarding, argument cv/ref forwarding, return-type assertions, constexpr `void` and `int` visits, exception handling, non-const visitor acceptance, explicit-void side effects, derived variant dispatch, and bad multiple-inheritance rejection.

## Dependencies
Depends on `<variant>`, `<cassert>`, `<memory>`, `<string>`, `<tuple>`, `<type_traits>`, `<utility>`, `test_macros.h`, and `variant_test_helpers.h`.

## Integration Points
Complements `visit.pass.cpp` by checking the explicit return type overload that is disabled in C++17 mode.

## Risks
Explicit return type can force conversions or discard values, so tests must confirm the visitor is still invoked with exact categories and side effects are preserved.

## Test/Build Signals
Unsupported before C++20 by `UNSUPPORTED: ... c++17`. Passing is compile/run success with static assertions and runtime assertions.
