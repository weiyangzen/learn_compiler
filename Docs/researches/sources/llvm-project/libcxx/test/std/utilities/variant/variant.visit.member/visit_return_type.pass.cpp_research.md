# Research: sources/llvm-project/libcxx/test/std/utilities/variant/variant.visit.member/visit_return_type.pass.cpp

## Purpose
Tests C++26 member `variant::visit<R>(Visitor&&)` explicit return-type overloads for `void` and non-void results.

## Important APIs/Data Structures
Uses `std::variant::visit<R>`, overloaded visitor helper, `ForwardingCallObject`, `ReturnFirst`, `ReturnArity`, `MakeEmptyT`, and derived variant classes.

## Control Flow
`main` runs tests for overload ambiguity, forwarding with `void` and `int`, exact return type via `decltype`, constexpr `void` and `int` visits, bad-variant-access exceptions, non-const visitor acceptance, side effects under explicit `void`, and derived variant dispatch.

## Dependencies
Depends on `<variant>`, `<cassert>`, `<memory>`, `<string>`, `<tuple>`, `<type_traits>`, `<utility>`, `test_macros.h`, and `variant_test_helpers.h`.

## Integration Points
Complements member `visit.pass.cpp` by focusing on the explicit return-type overload family introduced for C++26 member visit.

## Risks
Explicit `R` conversion can hide wrong visitor overload selection. Void-return visits must still evaluate side effects. Derived-variant logic shares the same risks as the deduced-return member visit test.

## Test/Build Signals
Unsupported through C++23. Passing requires all runtime assertions and constexpr static assertions under C++26.
