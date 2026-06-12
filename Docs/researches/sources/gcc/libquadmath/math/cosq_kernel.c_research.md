# Research: sources/gcc/libquadmath/math/cosq_kernel.c

## Purpose
Provides the internal kernel `__quadmath_kernel_cosq` for evaluating cosine accurately on the reduced interval around zero.

## Important APIs/Data Structures
- Internal API: `__float128 __quadmath_kernel_cosq(__float128 x, __float128 y)`.
- Static coefficient tables for short and long cosine/sine series: `SCOS*`, `COS*`, `SSIN*`.
- External lookup table: `__sincosq_table` with index macros `SINCOSL_*`.
- Bit helpers: `GET_FLT128_MSW64`, `SET_FLT128_WORDS64`.

## Control Flow
For very small `|x| < 0.1484375`, the kernel evaluates a direct even Chebyshev-style cosine polynomial, with an inexact-generation fast path for tiny values. For larger reduced arguments it decomposes `x` into a table value `h` and a tiny remainder `l`, computes `sin(l)` and `cos(l)-1` via short polynomials, and reconstructs `cos(h+l)` from tabled `sin(h)`/`cos(h)` high and low parts.

## Dependencies
Depends on `quadmath-imp.h` and the external `__sincosq_table`, which must be defined consistently elsewhere in the library.

## Integration Points
This kernel is called by `cosq` after argument reduction, and conceptually pairs with the sine kernel to implement the real trigonometric API. The table decomposition strategy is part of the library’s high-accuracy trig infrastructure.

## Risks
This is a numerically delicate internal kernel. Table/index corruption, wrong bit rounding when choosing `h`, or polynomial coefficient drift would degrade accuracy across all cosine evaluations.

## Test/Build Signals
No unit tests are present. Build requires the shared sine/cosine table symbol; comments document the intended approximation regions and provide the main maintenance signal.
