# Research: sources/linux/include/linux/typecheck.h

## Purpose
This header provides compile-time type-checking macros used to validate expressions, function pointers, and pointer types without generating runtime code.

## Important APIs/data structures
- `typecheck(type, x)` verifies that expression `x` is compatible with `type`.
- `typecheck_fn(type, function)` validates a function against a function-pointer type.
- `typecheck_pointer(x)` checks that an expression is a pointer type.

## Control flow
The macros create temporary typed expressions and compare pointer types in unevaluated or optimized-away contexts. Successful checks yield a truthy expression; mismatches trigger compiler diagnostics.

## Dependencies
The header has no includes and relies on compiler type compatibility behavior used throughout the kernel.

## Integration points
It is used by generic macros that need strong compile-time validation for arithmetic, callbacks, container helpers, and API contracts.

## Risks
The checks depend on compiler extensions and can be subtle around qualifiers, arrays, and function declarations. They validate types but not runtime object lifetime or value ranges.

## Test/build signals
Signals are compile-time only: valid uses build cleanly, while intentionally mismatched types fail during compilation.
