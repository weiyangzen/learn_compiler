# Research: sources/gcc/libquadmath/math/x2y2m1q.c

## Purpose
This file implements `__quadmath_x2y2m1q`, a numerically careful helper for computing `x^2 + y^2 - 1` without the large cancellation that would occur in straightforward evaluation when the sum is close to one.

## Important APIs/Data Structures
- `__float128 __quadmath_x2y2m1q (__float128 x, __float128 y)`.
- `static inline void add_split(...)`: exact two-term sum splitter using Dekker-style compensation.
- `mul_splitq`: exact-ish split product helper producing high and low parts of `x*x` and `y*y`.
- `compare` and `qsort`: sort partial terms by absolute value before compensated summation.
- Local array `vals[5]`: stores product high/low parts plus `-1`.

## Control Flow
1. Enter round-to-nearest mode.
2. Split `x*x` and `y*y` into high and low parts and place those plus `-1` in `vals`.
3. Sort the five terms by absolute value.
4. Repeatedly combine the two smallest active terms with `add_split`, then re-sort the remaining tail.
5. After the terms are arranged so each is small relative to the next, sum them linearly and return the result.

## Dependencies
- `quadmath-imp.h`
- `mul_splitq`
- `fabsq`
- `qsort`
- floating-point environment control

## Integration Points
- This is an internal numerical helper likely used by higher-level functions that need stable evaluation near the unit circle or hyperbolic identities.
- It demonstrates the same compensated-arithmetic style used elsewhere in libquadmath for hard cancellation problems.

## Risks
- The preconditions are narrow: `1 > X >= Y >= epsilon / 2` and `x^2 + y^2 >= 0.5`. Using it outside that range would invalidate the error argument.
- The implementation depends on `qsort` ordering by absolute value at each step; changing the summation strategy would need fresh numerical analysis.
- Because it mixes exact-split arithmetic with standard summation, rounding mode assumptions matter.

## Test/Build Signals
- Build signal: requires `qsort`, `fabsq`, and `mul_splitq`.
- Functional signal: tests should target cases where `x^2 + y^2` is extremely close to `1`, since naive evaluation would lose precision there.
- Numerical signal: compare against a high-precision reference and against the naive formula to confirm the cancellation improvement.
