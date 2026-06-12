# Research: sources/llvm-project/libcxx/include/__type_traits/is_volatile.h

## Purpose
Defines the public `std::is_volatile` trait and `is_volatile_v` variable template. It reports whether a type carries top-level `volatile` qualification and delegates the answer to the compiler builtin `__is_volatile`.

## Important APIs/Data Structures
`is_volatile<T>` derives from `_BoolConstant`; `is_volatile_v<T>` is the C++17 inline constexpr shorthand. Both are marked `_LIBCPP_NO_SPECIALIZATIONS` to preserve standard-library trait semantics.

## Control Flow
Template instantiation is a single builtin query, with no recursive metaprogramming. The variable template repeats the builtin directly instead of depending on the class member.

## Dependencies
Includes `__config` for libc++ feature macros and `integral_constant.h` for `_BoolConstant`.

## Integration Points
Consumed by other traits and constraints that need cv-qualified dispatch. It is part of the `<type_traits>` public surface through libc++ include aggregation.

## Risks
Correctness depends on compiler builtin behavior for references, arrays, functions, and cv-qualified aliases. User specialization would be non-conforming and is discouraged by the no-specializations marker.

## Test/Build Signals
Build signals are compile-only `static_assert` coverage for volatile/non-volatile object types and references, plus module/header self-sufficiency tests.
