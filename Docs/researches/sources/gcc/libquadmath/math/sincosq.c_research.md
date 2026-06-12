# Research: sources/gcc/libquadmath/math/sincosq.c

## Purpose
This file provides the public `sincosq` entry point for quad-precision simultaneous sine/cosine evaluation. Its job is dispatch: classify the input, bypass reduction for small magnitudes, reject infinities/NaNs appropriately, and route reduced arguments into the shared kernel.

## Important APIs/Data Structures
- `void sincosq (__float128 x, __float128 *sinx, __float128 *cosx)`: exported API.
- `GET_FLT128_MSW64`: extracts the high word for fast magnitude classification.
- `__quadmath_kernel_sincosq`: computes both outputs on a reduced interval.
- `__quadmath_rem_pio2q`: performs argument reduction into `y[0] + y[1]` with a quadrant index.
- `errno = EDOM`: set when the input is an infinity.

## Control Flow
1. Extract the high word of `x` and mask off the sign bit.
2. If `|x| <= pi/4`, call `__quadmath_kernel_sincosq (x, 0, ..., 0)` directly.
3. If `x` is Inf or NaN, store `x - x` into both outputs and set `EDOM` for infinities.
4. Otherwise reduce `x` by multiples of `pi/2` into `y[0]`, `y[1]`, and `n`.
5. Switch on `n & 3` to map the kernel results back to the correct quadrant, swapping output pointers and flipping signs as needed.

## Dependencies
- `quadmath-imp.h`
- `__quadmath_kernel_sincosq`
- `__quadmath_rem_pio2q`
- `isinfq`
- `errno` / `EDOM`

## Integration Points
- This is the user-visible wrapper around the quadmath trig kernel stack.
- The quadrant mapping mirrors the logic used by `sinq` and `tanq`, so any change in reduction conventions must stay synchronized with those entry points.
- The API writes results through caller-provided pointers, making it a performance-oriented alternative to separate `sinq` and `cosq` calls.

## Risks
- Pointer aliasing is intentional in the quadrant cases that swap outputs; edits must preserve the sign-fixup order.
- Error handling treats both outputs as NaN for Inf/NaN inputs, but only infinities trigger `errno`; changing that would affect observable libc behavior.
- Correctness depends on `__quadmath_rem_pio2q` returning the same quadrant convention the switch expects.

## Test/Build Signals
- Build signal: depends on the quadmath support macros and prototypes in `quadmath-imp.h`.
- Functional signal: tests should cover direct-kernel inputs, large reduced inputs, exact quadrant transitions, and Inf/NaN behavior including `errno` on infinity.
- Because the wrapper mostly permutes kernel outputs, cross-checking `sincosq` against separate `sinq`/`cosq` results is a strong regression test.
