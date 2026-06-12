# Research: sources/llvm-project/libcxx/include/__functional/pointer_to_unary_function.h

## Purpose
This header implements the removed/deprecated `std::pointer_to_unary_function` and unary `std::ptr_fun` adapter.

## Important APIs/Data Structures
`pointer_to_unary_function<Arg, Result>` stores a raw function pointer taking one argument and derives from `__unary_function<Arg, Result>`. `ptr_fun(Result (*)(Arg))` constructs the adapter.

## Control Flow
The call operator invokes the stored function pointer with the provided argument.

## Dependencies
It depends on `__config` and `__functional/unary_function.h`.

## Integration Points
This adapter is available only in legacy modes or when `_LIBCPP_ENABLE_CXX17_REMOVED_BINDERS` is enabled, supporting old code that predates lambdas and `mem_fn`.

## Risks
Null pointers are not checked, matching legacy behavior. Standard-mode gating and deprecation attributes are the main compatibility risks.

## Test/Build Signals
Tests should cover unary `ptr_fun`, typedef inheritance, deprecation diagnostics, and availability in C++14-and-earlier plus compatibility macro modes.
