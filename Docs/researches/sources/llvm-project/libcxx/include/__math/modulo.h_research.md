# Research: sources/llvm-project/libcxx/include/__math/modulo.h

## Purpose
Implements internal modulo-related math overloads for `fmod` and `modf`.

## Important APIs/Data Structures
`fmod` supports `float`, `double`, `long double`, and mixed arithmetic promotion. `modf` supports the three floating signatures with matching pointer output parameters.

## Control Flow
Wrappers call `__builtin_fmod*` or `__builtin_modf*`. Mixed `fmod` arguments are promoted and redispatched. `modf` writes the integral part through the caller-provided pointer and returns the fractional part.

## Dependencies
Uses `__config`, arithmetic enablement, `is_same`, and promotion traits.

## Integration Points
Backs `<cmath>` modulo APIs and shares standard libc++ math wrapper conventions.

## Risks
`modf` pointer type must match the floating overload exactly. `fmod` behavior for zero divisors, infinities, and NaNs relies on builtins and floating environment semantics.

## Test/Build Signals
Tests should cover fractional/integral splitting, signed zeros, invalid divisors, mixed arithmetic `fmod`, and pointer output correctness.
