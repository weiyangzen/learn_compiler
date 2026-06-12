# Research: sources/llvm-project/libcxx/test/std/utilities/const.wrap.class/helpers.h

## Purpose

This helper header defines a deliberately non-structural type used by `constant_wrapper` tests to verify fallback and constraint behavior.

## Important APIs/Data Structures

The only type is `NonStructural`. It has a constexpr constructor from `int`, a `get()` accessor, and a private `int value` data member. The private member makes the type non-structural for non-type template parameter use.

## Control Flow

There is no runtime control flow in the header. Tests construct `NonStructural` from user-defined operators and then inspect `get()` when operations fall back to runtime values.

## Dependencies

The header has no standard includes. It is protected by `TEST_STD_UTILITIES_CONST_WRAP_CLASS_HELPERS_H`.

## Integration Points

It is included by assignment, binary operator, comparison, member pointer, pseudo-mutator, unary operator, call, and subscript tests. It lets those tests prove `constant_wrapper` does not attempt to wrap non-structural operation results.

## Risks

Making `value` public or otherwise structural would invalidate the purpose of many negative constraints in sibling tests. Removing `constexpr` would make fallback tests less useful in constexpr contexts.

## Test/Build Signals

Signals are indirect: sibling tests should compile and pass. Constraint failures involving non-structural return types usually indicate this helper or the wrapper implementation changed behavior.
