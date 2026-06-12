# Research: sources/gcc/libquadmath/math/cosq.c

## Purpose
Implements quad-precision cosine `cosq` by combining fast kernel evaluation on small angles with full argument reduction for general inputs.

## Important APIs/Data Structures
- Public API: `__float128 cosq(__float128 x)`.
- Dependencies: `__quadmath_kernel_cosq`, `__quadmath_kernel_sinq`, `__quadmath_rem_pio2q`.
- Bit helpers: `GET_FLT128_MSW64`, `GET_FLT128_LSW64`.

## Control Flow
If `|x| <= pi/4`, the function calls `__quadmath_kernel_cosq` directly. If `x` is infinite or NaN, it returns NaN and sets `errno = EDOM` for pure infinities. Otherwise it reduces `x` by multiples of `pi/2` through `__quadmath_rem_pio2q`, then dispatches to sine or cosine kernels with sign changes based on `n mod 4`.

## Dependencies
Depends on `quadmath-imp.h`, the kernel sine/cosine implementations, and the argument-reduction routine.

## Integration Points
This is the public real cosine entry point. Complex functions that need `sincosq` or `cosq`-compatible semantics ultimately depend on the same kernel/reduction machinery.

## Risks
Correctness is dominated by argument reduction and quadrant mapping. Any mistake in the infinity check or `n&3` dispatch causes obvious trigonometric sign errors over wide input ranges.

## Test/Build Signals
No embedded tests. Build requires the internal kernel and reduction symbols; runtime signals include `EDOM` on infinite input and NaN propagation for invalid arguments.
