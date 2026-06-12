# Research: sources/llvm-project/libcxx/test/libcxx/utilities/any/small_type.pass.cpp

## Purpose
Tests libc++'s internal `std::any` small-object classification.

## Important APIs/Data Structures
`std::__any_imp::_IsSmallObject`, `std::any` internals, `small`/`large` from `any_helpers.h`, and custom aligned/oversized types.

## Control Flow
Static assertions cover small pointer-sized objects, noexcept requirements, exact size and alignment boundary cases, oversized types, over-aligned types, and types failing both constraints.

## Dependencies
Includes `<any>`, `test_macros.h`, and `any_helpers.h`; unsupported before C++17.

## Integration Points
Protects the small-buffer optimization policy used by libc++ `std::any`.

## Risks
Boundary constants are ABI/layout dependent. Destructor noexcept-ness is part of the classification and can be easy to regress.

## Test/Build Signals
Passing means the internal small-object predicate matches expected storage and exception-safety rules.
