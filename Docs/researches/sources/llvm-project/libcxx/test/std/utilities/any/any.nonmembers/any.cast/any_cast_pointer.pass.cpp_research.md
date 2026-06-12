# Research: sources/llvm-project/libcxx/test/std/utilities/any/any.nonmembers/any.cast/any_cast_pointer.pass.cpp

## Purpose
This test validates pointer overloads of `std::any_cast`. It checks `noexcept`, return types, null pointer input, empty `any`, correct and incorrect type matches, cv behavior, non-copyable query support, array decay, and function pointer handling.

## Important APIs/Data Structures
The APIs are `any_cast<T>(any*) noexcept` and `any_cast<T>(any const*) noexcept`. The file uses `ASSERT_NOEXCEPT`, `ASSERT_SAME_TYPE`, helper types `small` and `large`, `RTTI_ASSERT`, and `std::any_cast` pointer/value forms.

## Control Flow
`main` runs independent helper tests. The core `test_cast` template stores a helper value, probes bad types, retrieves mutable and const pointers, mutates through the returned pointer, and checks no additional objects were made. Additional helpers cover null, empty, non-copyable, array, and function pointer cases.

## Dependencies
The file includes `<any>`, `<type_traits>`, `<cassert>`, `test_macros.h`, and `any_helpers.h`.

## Integration Points
Pointer `any_cast` is the non-throwing query primitive used internally by reference/value `any_cast` implementations. The test verifies libc++'s type matching and decay boundaries.

## Risks
Function and array cases are easy to regress if construction decay and cast type matching diverge. Non-copyable casts are supported only as queries and must not imply that `any` can store non-copyable objects.

## Test/Build Signals
The file is a C++17-and-newer `.pass.cpp`. Passing requires compile-time return type checks, no throwing pointer casts, correct null results for mismatches, and stable object counters.
