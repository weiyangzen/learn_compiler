# Research: sources/llvm-project/libcxx/include/__functional/operations.h

## Purpose
This header defines standard arithmetic, bitwise, logical, and comparison function objects such as `plus`, `less`, and `equal_to`, including transparent `void` specializations in C++14-and-newer modes.

## Important APIs/Data Structures
The file contains operation templates deriving from `__unary_function` or `__binary_function` for legacy typedefs. C++14 `void` specializations use perfect forwarding and expose `is_transparent`. Internal `__desugars_to_v` and generic-transparent-comparator specializations identify operations equivalent to language operators.

## Control Flow
Each operation's call operator directly applies the corresponding built-in or overloaded operator, such as `+`, `-`, `<`, `==`, logical negation, or bitwise operations. Transparent specializations forward heterogeneous argument types and propagate noexcept from the underlying expression.

## Dependencies
It depends on legacy function bases, functional forward declarations, desugaring and transparent-comparator traits, integral traits, transparent-type helpers, forwarding, and `__config`.

## Integration Points
These function objects are used throughout algorithms, containers, searchers, and user code through `<functional>`. Internal desugaring traits help optimize or constrain algorithms that can reason about standard comparators.

## Risks
Operator semantics, heterogeneous forwarding, and transparent markers must match the standard. Any change to desugaring traits may affect algorithm dispatch and comparator assumptions. Legacy typedefs remain compatibility-sensitive.

## Test/Build Signals
Tests should cover every operation, transparent `void` specializations, heterogeneous comparisons, noexcept/constexpr behavior, legacy typedef presence by standard mode, and container/algorithm integration using standard comparators.
