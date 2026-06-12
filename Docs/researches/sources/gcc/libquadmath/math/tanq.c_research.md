# Research: sources/gcc/libquadmath/math/tanq.c

## Purpose
This file exports quad-precision tangent, `tanq`, and handles the same top-level classification and `pi/2`-quadrant dispatch pattern used by the other trig entry points.

## Important APIs/Data Structures
- `__float128 tanq(__float128 x)`: exported API.
- `GET_FLT128_MSW64`, `GET_FLT128_LSW64`
- `__quadmath_kernel_tanq`
- `__quadmath_rem_pio2q`
- `errno` / `EDOM`

## Control Flow
1. Extract and absolute-value the high word of `x`.
2. If `|x| <= pi/4`, call `__quadmath_kernel_tanq(x, 0, 1)` directly.
3. If `x` is Inf or NaN:
   - pure infinity sets `errno = EDOM`;
   - return `x - x` as NaN.
4. Otherwise reduce `x` by `pi/2` into `y[0] + y[1]`.
5. Call `__quadmath_kernel_tanq` with `iy = 1` for even quadrants and `iy = -1` for odd quadrants so the kernel returns either `tan` or `-1/tan`.

## Dependencies
- `quadmath-imp.h`
- `__quadmath_kernel_tanq`
- `__quadmath_rem_pio2q`
- libc error machinery

## Integration Points
- This is the public wrapper above `tanq_kernel.c`.
- Its quadrant parity contract (`1 - ((n & 1) << 1)`) must match the kernel’s interpretation of `iy`.
- It shares special-value policy with `sinq` and `sincosq`.

## Risks
- The compact parity expression is easy to misread; changing it incorrectly flips odd-quadrant reciprocal behavior.
- Infinity detection again depends on reading both the high and low words to distinguish NaN payloads from infinities.
- The unreduced fast path and reduced path both feed the same kernel, so kernel preconditions must remain valid in both call modes.

## Test/Build Signals
- Build signal: straightforward if quadmath reduction and kernel symbols are present.
- Functional signal: tests should hit all quadrant parities, arguments near poles of tangent, and Inf/NaN handling.
- Cross-check signal: `tanq(x)` should be consistent with `sinq(x) / cosq(x)` away from cosine zeros, with special attention to reduced odd quadrants.
