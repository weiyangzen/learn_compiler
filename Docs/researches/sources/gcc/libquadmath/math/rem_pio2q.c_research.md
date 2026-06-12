# Research: sources/gcc/libquadmath/math/rem_pio2q.c

## Purpose
Reduces a quad argument modulo `pi/2`, returning both the remainder split into two or three pieces and the quadrant multiple needed by trig kernels.

## Important APIs/Data Structures
- `static int __quadmath_kernel_rem_pio2(...)`: internal high-precision reducer operating on 24-bit chunks.
- `int32_t __quadmath_rem_pio2q(__float128 x, __float128 *y)`: exported quad reducer.
- Large `two_over_pi[]` table containing 24-bit chunks of `2/pi`.
- `PIo2[]` chunk table and split constants `PI_2_1`, `PI_2_1t`.

## Control Flow
- The kernel builds the relevant chunked product of `x * 2/pi`, distills it into 24-bit integer pieces, determines the octant, and reconstructs the remainder pieces according to the requested precision.
- The public quad entry first fast-paths `|x| <= pi/4`, then a near-`pi/2` region where a short split-constant subtraction is enough.
- NaN/Inf inputs return NaN pieces immediately.
- Large arguments are decomposed into 24-bit chunks from the quad mantissa, fed through the kernel, and the resulting double pieces are recombined into two `__float128` outputs with sign restoration.

## Dependencies
- Includes `quadmath-imp.h` and `<math.h>`.
- Uses `scalbn` and `floor` in the kernel, plus quad bit-extraction macros in the public wrapper.

## Integration Points
- This is the argument-reduction engine that quad trigonometric functions depend on before calling kernel sine/cosine polynomials.
- The returned multiple `n` is the quadrant/octant selector consumed by those higher-level trig routines.

## Risks
- The chunked reduction algorithm is table-driven and precision-sensitive; incorrect recomputation or carry handling will corrupt trig results globally.
- Fast paths near `pi/2` and the chunk decomposition both rely on exact split constants and mantissa extraction.

## Test/Build Signals
- The file contains extensive algorithm documentation, including chunk widths, precision modes, and reconstruction strategy.
- Tests should stress small fast-path inputs, values near odd multiples of `pi/2`, huge magnitudes, and NaN/Inf behavior.
