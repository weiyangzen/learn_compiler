# Research: sources/llvm-project/libcxx/include/__type_traits/is_within_lifetime.h

## Purpose
Provides C++26 `std::is_within_lifetime`, a consteval query used to check whether a pointer refers to an object within its lifetime during constant evaluation.

## Important APIs/Data Structures
`is_within_lifetime(const T*)` is a `consteval bool` wrapper around `__builtin_is_within_lifetime` when the builtin is available under `_LIBCPP_STD_VER >= 26`.

## Control Flow
The function accepts a pointer and immediately returns the builtin result. Because it is consteval, misuse is diagnosed at compile time rather than becoming runtime code.

## Dependencies
Only depends on `__config` and compiler support for `__builtin_is_within_lifetime`.

## Integration Points
Integrates with C++26 lifetime introspection and can support constexpr library components that need to distinguish active union members or storage reuse.

## Risks
Availability is entirely feature-gated; portability depends on the frontend builtin. The API is sensitive to constant-evaluation lifetime rules and should not be reimplemented by pointer arithmetic.

## Test/Build Signals
Expected signals are C++26 compile tests exercising active/inactive objects and header availability checks on compilers with and without the builtin.
