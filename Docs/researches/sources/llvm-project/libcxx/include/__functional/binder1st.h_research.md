# Research: sources/llvm-project/libcxx/include/__functional/binder1st.h

## Purpose
This header implements the removed/deprecated `std::binder1st` and `std::bind1st` legacy adapters.

## Important APIs/Data Structures
`binder1st<Operation>` stores an operation and a value of `Operation::first_argument_type`, derives from `__unary_function<Operation::second_argument_type, Operation::result_type>`, and exposes two call operators. `bind1st` constructs it.

## Control Flow
On invocation, the stored value is passed as the first argument and the caller-provided argument is passed as the second argument to `op`.

## Dependencies
It depends on `__config` and `__functional/unary_function.h`.

## Integration Points
This adapter exists only in C++14-and-earlier or when `_LIBCPP_ENABLE_CXX17_REMOVED_BINDERS` is enabled. It is a legacy counterpart to modern `bind` and `bind_front`.

## Risks
The implementation depends on legacy nested typedefs. Removing or changing it affects source compatibility for old code and compatibility-macro users.

## Test/Build Signals
Compile tests should cover availability by standard mode and macro, deprecation diagnostics, mutable and const argument overloads, and operation typedef compatibility.
