# Research: sources/gcc/libquadmath/math/fabsq.c

## Purpose
Implements quad-precision absolute value `fabsq` by clearing the sign bit.

## Important APIs/Data Structures
- Public API: `__float128 fabsq(__float128 x)`.
- Bit helpers: `GET_FLT128_MSW64`, `SET_FLT128_MSW64`.

## Control Flow
There is no branching. The function reads the most-significant word, masks off the sign bit, writes the modified word back, and returns the result.

## Dependencies
Depends only on `quadmath-imp.h` and the expected IEEE-128 sign-bit location.

## Integration Points
`fabsq` is used heavily throughout the subset, including `atan2q`, complex inverse functions, and special-function kernels. It is one of the core low-level primitives in libquadmath.

## Risks
Low-level representation assumptions are the only real risk. Because so many files depend on `fabsq`, a regression here would be systemic.

## Test/Build Signals
No local tests. Successful compilation of the bit macros is the main build signal.
