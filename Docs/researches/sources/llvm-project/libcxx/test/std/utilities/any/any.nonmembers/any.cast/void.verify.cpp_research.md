# Research: sources/llvm-project/libcxx/test/std/utilities/any/any.nonmembers/any.cast/void.verify.cpp

## Purpose
This compile-time test verifies that pointer overloads of `std::any_cast` reject `void` as the requested `ValueType`.

## Important APIs/Data Structures
The APIs are `const T* any_cast(const any*) noexcept` and `T* any_cast(any*) noexcept`. The test uses const and non-const `std::any` values and expected static assertion diagnostics stating that `_ValueType` may not be void.

## Control Flow
`test` contains two blocks. One casts a pointer to a const `std::any` with `ValueType=void`; the other does the same for a mutable `std::any`. Both lines are annotated as expected compile errors.

## Dependencies
The file includes `<any>` only and relies on Clang verify diagnostic matching.

## Integration Points
It guards the pointer `any_cast` constraints for an invalid object type request that cannot produce a usable typed pointer.

## Risks
The test is diagnostic-text sensitive and does not cover `const void` or volatile void spelling separately.

## Test/Build Signals
This `.verify.cpp` passes when compilation fails at the annotated lines with the expected static assertion. It is disabled for pre-C++17 standards.
