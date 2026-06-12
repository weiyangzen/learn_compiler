# Research: sources/gcc/libquadmath/math/signbitq.c

## Purpose
Exposes the sign bit of a quad value as an integer predicate.

## Important APIs/Data Structures
- `int signbitq(__float128 x)`: exported sign test.
- `__builtin_signbit`: compiler builtin used directly.

## Control Flow
- Delegates entirely to `__builtin_signbit(x)` and returns the result.

## Dependencies
- Includes `quadmath-imp.h`.
- Depends on the compiler builtin supporting `__float128`.

## Integration Points
- Used by `lgammaq.c` and potentially by external callers needing a quad-specific sign predicate.
- Keeps sign detection aligned with compiler semantics rather than reimplementing it with bit macros.

## Risks
- Portability depends on the compiler's `__builtin_signbit` accepting quad values.
- Because the implementation is trivial, it can be tempting to inline elsewhere and create inconsistent behavior.

## Test/Build Signals
- No local complexity or self-test exists.
- Tests should cover positive/negative normals, signed zero, infinities, and NaNs.
