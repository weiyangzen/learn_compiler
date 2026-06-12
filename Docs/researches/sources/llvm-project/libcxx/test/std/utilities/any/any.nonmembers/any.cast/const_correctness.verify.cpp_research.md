# Research: sources/llvm-project/libcxx/test/std/utilities/any/any.nonmembers/any.cast/const_correctness.verify.cpp

## Purpose
This compile-time test verifies that `std::any_cast` cannot cast away constness from const `std::any` objects. It targets invalid non-const lvalue and rvalue reference requests from const lvalue and const rvalue `any`.

## Important APIs/Data Structures
The focus is `template<class ValueType> ValueType any_cast(any const&)` and const-rvalue usage. Local marker types `TestType` and `TestType2` drive invalid instantiations. Expected diagnostics are captured with `expected-error-re` and `expected-note`.

## Control Flow
`test` creates a `std::any` and casts it through const lvalue and const rvalue references. Every cast request is invalid and annotated with the expected static assertion emitted from `<any>`.

## Dependencies
The file includes `<any>`. It also sets `ADDITIONAL_COMPILE_FLAGS: -Xclang -verify-ignore-unexpected=error` so the test focuses on required static assertions despite possible follow-on instantiation errors.

## Integration Points
This guards the const-correct overload constraints for `any_cast`, complementing runtime reference/value cast tests.

## Risks
Because verify tests match diagnostic text, implementation wording changes can cause failures. The ignore-unexpected flag makes the test robust to extra Clang diagnostics but could hide unrelated compiler noise.

## Test/Build Signals
This C++17-and-newer `.verify.cpp` passes only when the annotated invalid casts fail with the expected static assertion diagnostics.
