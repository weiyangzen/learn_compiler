# Research: sources/llvm-project/libcxx/test/std/utilities/any/any.nonmembers/any.cast/any_cast_request_invalid_value_category.verify.cpp

## Purpose
This compile-time verification test checks that invalid `std::any_cast` value-category requests are rejected. It covers const lvalue `any` to non-const lvalue references, lvalue `any` to rvalue references, and rvalue `any` to lvalue references.

## Important APIs/Data Structures
The targeted API is `template<class ValueType> ValueType any_cast(any&&)` together with related lvalue overload resolution. The test uses `std::any`, a local `TestType`, and `expected-error`/`expected-note` annotations consumed by Clang's verify mode.

## Control Flow
The file defines three functions, each issuing invalid casts. Each statement is annotated with expected diagnostics from the `<any>` implementation and the instantiation location. The code is not intended to run.

## Dependencies
It includes `<any>` only. Diagnostic matching depends on libc++'s static assertion strings in the `any_cast` overloads.

## Integration Points
This verifies the public constraints on `any_cast` and their diagnostics. It protects the boundary where template substitution could otherwise allow unsafe reference binding.

## Risks
Diagnostic text changes in the library or compiler can break the test even if semantic constraints are still correct. Some diagnostics are regex-based to reduce fragility, but binding errors remain compiler-dependent.

## Test/Build Signals
The `.verify.cpp` suffix means success is expected compiler failure with matching diagnostics. It is disabled before C++17 and should not produce an executable.
