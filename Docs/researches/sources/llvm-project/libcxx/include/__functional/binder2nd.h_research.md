# Research: sources/llvm-project/libcxx/include/__functional/binder2nd.h

## Purpose
This header implements the removed/deprecated `std::binder2nd` and `std::bind2nd` legacy adapters.

## Important APIs/Data Structures
`binder2nd<Operation>` stores an operation and a value of `Operation::second_argument_type`, derives from `__unary_function<Operation::first_argument_type, Operation::result_type>`, and exposes mutable and const argument call operators. `bind2nd` constructs the wrapper.

## Control Flow
On invocation, the caller-provided argument is passed first and the stored value is passed second to `op`.

## Dependencies
It depends on `__config` and `__functional/unary_function.h`.

## Integration Points
The adapter is available only in C++14-and-earlier or under `_LIBCPP_ENABLE_CXX17_REMOVED_BINDERS`, preserving compatibility with pre-C++11 functional idioms.

## Risks
Legacy typedef assumptions and deprecation availability are the main risks. Modernizing the signatures would alter compatibility with code that relies on exact old behavior.

## Test/Build Signals
Tests should cover `bind2nd` behavior, deprecation diagnostics, macro-enabled C++17+ builds, const/mutable argument overloads, and operations with classic typedefs.
