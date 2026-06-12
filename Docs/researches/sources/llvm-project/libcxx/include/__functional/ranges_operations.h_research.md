# Research: sources/llvm-project/libcxx/include/__functional/ranges_operations.h

## Purpose
This C++20 header implements `std::ranges` comparison function objects: `equal_to`, `not_equal_to`, `less`, `less_equal`, `greater`, and `greater_equal`.

## Important APIs/Data Structures
Each ranges comparator is a stateless transparent function object with constrained templated `operator()`. Equality comparators require `equality_comparable_with`; ordering comparators require `totally_ordered_with`. The header also specializes internal desugaring and generic-transparent-comparator traits.

## Control Flow
Each call operator forwards its arguments and evaluates the canonical comparison expression. `not_equal_to`, `less_equal`, `greater`, and `greater_equal` are expressed in terms of `==` or `<` to match ranges comparison semantics.

## Dependencies
It depends on equality and total-order concepts, desugaring traits, transparent-comparator traits, forwarding, and `__config`.

## Integration Points
Ranges algorithms and containers can use these comparators for constrained heterogeneous comparisons. Internal traits allow other libc++ code to recognize equivalent comparator behavior.

## Risks
The requires clauses must match the ranges standard. Rewriting comparisons incorrectly can alter semantics for user-defined comparison operators. Trait specializations affect algorithm assumptions.

## Test/Build Signals
Tests should cover constrained invocability, heterogeneous comparable types, non-comparable rejection, transparent marker presence, noexcept/constexpr behavior, and algorithms using ranges comparators.
