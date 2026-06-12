# Research: sources/llvm-project/libcxx/include/__functional/binary_function.h

## Purpose
This header provides the removed/deprecated `std::binary_function` compatibility type and libc++'s internal layout-preserving base alias for binary function object typedefs.

## Important APIs/Data Structures
`binary_function<Arg1, Arg2, Result>` defines `first_argument_type`, `second_argument_type`, and `result_type` in pre-C++17 compatibility modes. `__binary_function_keep_layout_base` conditionally provides the same typedefs for older standards or compatibility macros without exposing the removed public type. `__binary_function` aliases the appropriate base.

## Control Flow
There is no runtime control flow. Preprocessor conditions choose between the deprecated public base and the internal layout-compatible base.

## Dependencies
The header only depends on `__config`.

## Integration Points
Legacy function objects, negators, binders, pointer adaptors, `mem_fn`, `function`, and operations use `__binary_function` to provide historical typedefs without changing object layout.

## Risks
Changing conditionals can break source compatibility for old code or ABI/layout expectations for standard function objects. Deprecation attributes must remain aligned with C++ standard modes and libc++ compatibility macros.

## Test/Build Signals
Tests should compile functional adaptors across C++03 through C++20+ modes, with and without `_LIBCPP_ENABLE_CXX17_REMOVED_UNARY_BINARY_FUNCTION` and `_LIBCPP_ENABLE_CXX20_REMOVED_BINDER_TYPEDEFS`.
