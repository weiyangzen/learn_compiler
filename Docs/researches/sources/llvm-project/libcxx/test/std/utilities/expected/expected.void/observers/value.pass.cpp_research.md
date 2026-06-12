# Research: sources/llvm-project/libcxx/test/std/utilities/expected/expected.void/observers/value.pass.cpp

## Purpose
This libc++ conformance test validates `std::expected<void, E>::value()` for the C++23 `void` specialization. It checks that all value-category overloads are callable when the object has a value, return `void`, and throw `std::bad_expected_access<E>` carrying the stored error when the object is unexpected.

## Important APIs/Data Structures
The central API is `std::expected<void, int>::value()` across `const&`, `&`, `&&`, and `const&&` use sites. The test also observes `std::bad_expected_access<int>::error()` and uses `std::unexpect` to construct the error state.

## Control Flow
`test()` creates valued `expected<void, int>` objects for each cv/ref case, calls `value()`, and uses `static_assert` to pin the return type to `void`. `testException()` constructs an unexpected object and verifies the thrown exception only when exceptions are enabled. `main()` runs both runtime checks and a constant-evaluation pass.

## Dependencies
The file depends on `<expected>`, `<concepts>`, `<type_traits>`, `<utility>`, `<cassert>`, `MoveOnly.h`, and `test_macros.h`. `MoveOnly.h` is included but not used directly in this file.

## Integration Points
It integrates with the libc++ test driver through `UNSUPPORTED` annotations excluding pre-C++23 modes. It exercises the public `<expected>` observer contract and the exception type used by other `expected` tests.

## Risks
Regressions can hide in ref-qualified overload forwarding, especially if the `void` specialization is implemented separately from non-void `expected`. Exception-disabled configurations skip the negative-path behavior, so build matrices need exception-enabled coverage to catch lost error propagation.

## Test/Build Signals
Successful signals are runtime assertion success, `static_assert(test())`, and correct C++23-or-newer compilation. The exception path should catch `std::bad_expected_access<int>` and observe `error() == 5`.
