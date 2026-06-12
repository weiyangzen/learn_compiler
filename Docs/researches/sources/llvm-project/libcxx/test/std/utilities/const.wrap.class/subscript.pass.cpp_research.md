# Research: sources/llvm-project/libcxx/test/std/utilities/const.wrap.class/subscript.pass.cpp

## Purpose

This test verifies the static subscript operator of `std::constant_wrapper`, including constexpr index wrapping, runtime fallback, n-ary subscripting, overload selection, and move-only arguments.

## Important APIs/Data Structures

Fixtures include `MoveOnlyIndex`, `Nary`, `OverloadSet`, `ReturnNonStructural`, `CWOnly`, `ThrowingSubscript`, `NothrowSubscript`, `arr`, and `Poison`. Concepts `HasSubscript` and `HasNothrowSubscript` inspect availability and exception specifications.

## Control Flow

Static assertions establish constraints and `noexcept`. `test()` indexes arrays with runtime and constexpr indices, tests nullary and n-ary subscript calls, mixes constexpr/runtime arguments, forwards move-only objects, chooses overloads, and handles non-structural returns.

## Dependencies

It includes `<cassert>`, `<concepts>`, `<utility>`, `helpers.h`, and `MoveOnly.h`. C++26 mode is required.

## Integration Points

This file protects `constant_wrapper` integration with the C++23 multidimensional subscript model and the C++26 constexpr-parameter machinery. It complements `call.pass.cpp` with index-expression semantics.

## Risks

The implementation must choose the constexpr path only when all arguments are constexpr parameters and the wrapped result is valid. Wrong forwarding can break move-only arguments or instantiate poisoned templates.

## Test/Build Signals

Compile-time concept checks and `static_assert(test())` validate wrapper results. Runtime assertions cover fallback paths and move-only returned values.
