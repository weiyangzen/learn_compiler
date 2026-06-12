# Research: sources/llvm-project/libcxx/include/__cxx03/__functional/binary_function.h

## Purpose
Defines the legacy `std::binary_function` typedef base and libc++ internal alias used by old adaptors.

## Important APIs/Data Structures
Primary declarations and helpers observed in this header include `_LIBCPP_TEMPLATE_VIS`, `first_argument_type`, `second_argument_type`, `result_type`, `__binary_function_keep_layout_base`, `_Arg1`, `_Arg2`, `_Result`, `__binary_function`. Notable configuration or feature switches include standard libc++ include guards/configuration only.

## Control Flow
Constructors store the wrapped callable, pointer, predicate, or bound value; `operator()` forwards arguments to the stored operation; helper factories return the adaptor with deduced template arguments. Trait-only headers resolve behavior at compile time through partial specialization.

## Dependencies
Direct includes: `<__cxx03/__config>`.

## Integration Points
Forms part of C++03 `<functional>` and supports bind placeholders, callable wrappers, comparison/arithmetic functors, unordered-container hashing, and legacy adaptable function APIs.

## Risks
Legacy adaptors depend on nested typedefs and C++03-compatible signatures. Small declaration changes can break old user functors, overload resolution, deprecated API availability, or ABI-visible adaptor layout.

## Test/Build Signals
Run functional conformance tests for typedef availability, const calls, factory helpers, invocation behavior, and old-style user-defined functors.
