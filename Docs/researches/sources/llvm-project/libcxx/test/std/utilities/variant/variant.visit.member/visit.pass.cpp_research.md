# Research: sources/llvm-project/libcxx/test/std/utilities/variant/variant.visit.member/visit.pass.cpp

## Purpose
Validates C++26 member `variant::visit(Visitor&&)` with deduced return type: visitor forwarding, alternative forwarding, return category preservation, constexpr operation, bad-variant-access throwing, non-const visitor acceptance, and derived-from-variant support.

## Important APIs/Data Structures
Uses `std::variant::visit`, `std::bad_variant_access`, `ForwardingCallObject`, `ReturnFirst`, `ReturnArity`, `MakeEmptyT`, and derived variant classes including intentionally confusing base classes.

## Control Flow
`main` runs focused helpers. Forwarding tests inspect static state in `ForwardingCallObject`. Constexpr tests use `static_assert`. Exception tests force valueless state and expect `std::bad_variant_access`. Derived tests ensure member visit dispatches through the actual variant base, not shadowing members or ADL `std::get` overloads.

## Dependencies
Depends on `<variant>`, `<cassert>`, `<memory>`, `<string>`, `<tuple>`, `<type_traits>`, `<utility>`, `test_macros.h`, and `variant_test_helpers.h`.

## Integration Points
Targets the C++26 member-visit API while sharing visitor helpers with older non-member visit tests.

## Risks
Forwarding qualifiers must preserve both visitor value category and contained alternative category. Derived-variant handling is vulnerable to implementation shortcuts that look up `index`, `valueless_by_exception`, or internal members through the wrong base.

## Test/Build Signals
Unsupported through C++23. Passing requires runtime assertions and constexpr checks under C++26 mode.
