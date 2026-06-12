# Research: sources/llvm-project/libcxx/test/std/utilities/const.wrap.class/call.pass.cpp

## Purpose

This test verifies the static call operator of `std::constant_wrapper`, including constexpr-parameter dispatch, runtime fallback, overload selection, `void` returns, move-only arguments, and member pointer invocation.

## Important APIs/Data Structures

Important local fixtures include `MoveOnlyFn`, `OverloadSet`, `ReturnNonStructural`, `CWOnly`, `S`, function pointers `nothrow_call` and `throwing_call`, plus `Poison` to detect unintended wrapper argument substitution. It uses `std::is_invocable_v` and `std::is_nothrow_invocable_v`.

## Control Flow

Static assertions establish invocability and `noexcept`. `test()` invokes wrappers with all-runtime arguments, mixed runtime and constexpr arguments, only constexpr arguments, nullary functions, `void` returns, move-only values, overload sets, non-structural returns, and member function/data access.

## Dependencies

It includes `<cassert>`, `<concepts>`, `<functional>`, `<type_traits>`, `<utility>`, `helpers.h`, and `MoveOnly.h`. C++26 is required.

## Integration Points

This test is central to `constant_wrapper`'s metaprogramming purpose: calls made entirely from constexpr parameters should become new `constant_wrapper` values, while mixed calls should behave like normal `std::invoke`.

## Risks

The implementation must preserve forwarding and value categories for runtime arguments while using `remove_cvref_t<Args>::value` only when all arguments model constexpr parameters. Incorrect fallback can instantiate poisonous templates or wrap non-structural return types.

## Test/Build Signals

Signals include invocability static assertions, `static_assert(test())`, and runtime assertions for fallback paths and move-only result values.
