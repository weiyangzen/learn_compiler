# Research: sources/llvm-project/libcxx/include/__functional/binary_negate.h

## Purpose
This header implements the removed/deprecated `std::binary_negate` and `std::not2` adapters for binary predicates.

## Important APIs/Data Structures
`binary_negate<Predicate>` stores a predicate and derives from `__binary_function<Predicate::first_argument_type, Predicate::second_argument_type, bool>`. `not2` constructs the adapter.

## Control Flow
The call operator accepts two arguments using the predicate's legacy typedefs and returns the logical negation of `__pred_(__x, __y)`.

## Dependencies
It depends on `__config` and `__functional/binary_function.h`.

## Integration Points
This is exposed through `<functional>` in standard modes up to C++17, or later when `_LIBCPP_ENABLE_CXX20_REMOVED_NEGATORS` is enabled.

## Risks
The adapter only works with predicates exposing old typedefs, so accidental modernization can break compatibility tests. Deprecation visibility is controlled by standard mode and compatibility macros.

## Test/Build Signals
Compile and runtime tests should cover `not2` in legacy modes, deprecation diagnostics, macro-enabled C++20+ builds, const invocation, and predicates with expected typedefs.
