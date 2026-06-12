# Research: sources/llvm-project/libcxx/test/std/utilities/variant/variant.visit/visit.pass.cpp

## Purpose
Validates non-member `std::visit(Visitor&&, Variants&&...)` with deduced return type across zero, one, and multiple variants.

## Important APIs/Data Structures
Uses `std::visit`, `std::variant`, `std::bad_variant_access`, `ForwardingCallObject`, `ReturnFirst`, `ReturnArity`, `MakeEmptyT`, and derived variant classes. Includes SFINAE probes for valid visit arguments.

## Control Flow
Forwarding helpers visit zero through four variants and assert visitor and alternative cv/ref categories. Return-type helpers use `static_assert`. Constexpr helpers verify compile-time visitation. Exception helpers force valueless variants. Derived and SFINAE tests check accepted public single-variant inheritance and reject ambiguous/private/non-variant inputs.

## Dependencies
Depends on `<variant>`, `<cassert>`, `<memory>`, `<string>`, `<tuple>`, `<type_traits>`, `<utility>`, `test_macros.h`, and `variant_test_helpers.h`.

## Integration Points
This is the main C++17 `std::visit` conformance test and shares helpers with the explicit-return and member-visit files.

## Risks
Multi-variant visitation creates a cross-product of alternatives where forwarding and exception checks can regress independently. Derived variant support must avoid ambiguous base selection and shadowed member names.

## Test/Build Signals
Unsupported before C++17. Passing requires successful compile, runtime assertions, and constexpr `static_assert`s embedded in helper functions.
