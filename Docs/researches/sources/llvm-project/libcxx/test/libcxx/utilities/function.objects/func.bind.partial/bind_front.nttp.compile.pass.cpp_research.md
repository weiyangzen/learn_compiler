# Research: sources/llvm-project/libcxx/test/libcxx/utilities/function.objects/func.bind.partial/bind_front.nttp.compile.pass.cpp

## Purpose

This compile-only test verifies the C++26 `std::bind_front<NTTP>` form when no additional arguments are bound. The key requirement checked here is that the resulting type is empty.

## Important APIs/Data Structures

The test instantiates `std::bind_front` with several non-type template parameters: `std::integral_constant<int, 0>{}`, a non-empty function object value, a function pointer, a member object pointer, and a member function pointer. Each result type is checked with `std::is_empty_v`.

## Control Flow

There is no runtime control flow. The file consists of type aliases using `decltype(std::bind_front<...>())` and `static_assert`s confirming that each result type is empty.

## Dependencies

The file includes `<functional>` and `<type_traits>`. It is gated with `REQUIRES: std-at-least-c++26`.

## Integration Points

This test targets the C++26 NTTP overload of `std::bind_front` and its storage model. It protects the optimization that the callable value can be represented in the type rather than as stored object state when no bound arguments are present.

## Risks

The result type must remain empty even for a non-empty function object NTTP. Implementations that accidentally store the NTTP object as a data member would fail these assertions and lose empty-type guarantees.

## Test/Build Signals

The passing signal is successful C++26 compilation with all `std::is_empty_v` assertions true. There are no runtime checks.
