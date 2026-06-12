# Research: sources/llvm-project/libcxx/include/__functional/unary_function.h

## Purpose
This header provides the removed/deprecated `std::unary_function` compatibility type and libc++'s internal layout-preserving base alias for unary function object typedefs.

## Important APIs/Data Structures
`unary_function<Arg, Result>` defines `argument_type` and `result_type` in legacy modes. `__unary_function_keep_layout_base` conditionally provides those typedefs without exposing the removed public type. `__unary_function` aliases either the deprecated public type or the internal base depending on standard mode and compatibility macros.

## Control Flow
There is no runtime control flow. Preprocessor conditions select the compatibility surface.

## Dependencies
It depends only on `__config`.

## Integration Points
Legacy adapters, `reference_wrapper`, `function`, `operations`, and hash specializations use unary-function typedef bases for source compatibility.

## Risks
Changing typedef availability can break old user code or conformance tests. The internal base preserves empty layout while conditionally exposing removed typedefs.

## Test/Build Signals
Tests should compile in C++03/C++11/C++14/C++17+ modes and with `_LIBCPP_ENABLE_CXX17_REMOVED_UNARY_BINARY_FUNCTION` and `_LIBCPP_ENABLE_CXX20_REMOVED_BINDER_TYPEDEFS`.
