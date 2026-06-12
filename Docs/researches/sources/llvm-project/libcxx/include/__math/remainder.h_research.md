# Research: sources/llvm-project/libcxx/include/__math/remainder.h

## Purpose
Defines internal overloads for IEEE-style remainder functions `remainder` and `remquo`.

## Important APIs/Data Structures
Both functions support `float`, `double`, `long double`, and arithmetic promotion overloads. `remquo` additionally accepts an `int*` for quotient bits.

## Control Flow
Exact floating overloads call corresponding builtins. Arithmetic templates promote operands and redispatch, preserving the `int*` output for `remquo`.

## Dependencies
Uses `__config`, arithmetic SFINAE traits, `is_same`, and promotion traits.

## Integration Points
Provides public `<cmath>` overload behavior and complements `fmod` from `modulo.h`.

## Risks
`remainder` uses nearest-integer quotient semantics, not truncation. `remquo` quotient-bit output is implementation-sensitive and must remain wired to the caller's pointer.

## Test/Build Signals
Tests should compare against expected tie behavior, quotient-bit writes, signed zero handling, NaNs, infinities, and mixed arithmetic return types.
