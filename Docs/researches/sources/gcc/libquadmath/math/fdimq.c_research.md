# Research: sources/gcc/libquadmath/math/fdimq.c

## Purpose
Implements quad-precision positive difference `fdimq`, returning `max(x-y, 0)` with overflow detection.

## Important APIs/Data Structures
- Public API: `__float128 fdimq(__float128 x, __float128 y)`.
- Helpers: `__builtin_islessequal`, `math_narrow_eval`, `isinfq`, `errno`.
- Error constant: `ERANGE`.

## Control Flow
The function first returns `0` when `x <= y`. Otherwise it computes the narrowed difference `x - y`, and if that result is infinite while both inputs are finite it sets `errno = ERANGE` before returning the difference.

## Dependencies
Depends on `quadmath-imp.h` for predicates, narrowing helpers, and errno definitions.

## Integration Points
This is a standalone arithmetic utility in the libquadmath API. It relies on the runtime’s consistent infinity detection and errno policy.

## Risks
The implementation is simple, but its observable behavior includes both numeric output and errno side effects. Toolchains that optimize aggressively around floating-point exceptions and narrowing semantics are the main compatibility concern.

## Test/Build Signals
No local tests. Build success requires the narrowing helper and errno support; runtime overflow signaling is the primary special behavior.
