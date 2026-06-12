# Research: sources/gcc/libquadmath/math/sinq.c

## Purpose
This file exports quad-precision sine, `sinq`, and performs the top-level argument classification and quadrant dispatch before calling reduced-argument sine or cosine kernels.

## Important APIs/Data Structures
- `__float128 sinq(__float128 x)`: exported API.
- `GET_FLT128_MSW64` / `GET_FLT128_LSW64`: used to inspect magnitude and distinguish pure infinity from NaN payloads.
- `__quadmath_kernel_sinq`
- `__quadmath_kernel_cosq`
- `__quadmath_rem_pio2q`
- `errno` / `EDOM`

## Control Flow
1. Read the most significant word and clear the sign bit.
2. If `|x| <= pi/4`, call `__quadmath_kernel_sinq(x, 0, 0)` directly.
3. If `x` is Inf or NaN:
   - pure infinity sets `errno = EDOM`;
   - the function returns `x - x` to produce NaN.
4. Otherwise reduce `x` with `__quadmath_rem_pio2q`.
5. Use `n & 3` to map the reduced argument to:
   - sine kernel
   - cosine kernel
   - negated sine kernel
   - negated cosine kernel

## Dependencies
- `quadmath-imp.h`
- `__quadmath_kernel_sinq`
- `__quadmath_kernel_cosq`
- `__quadmath_rem_pio2q`
- libc error handling and quadmath classifiers

## Integration Points
- This is the public sine wrapper above the kernel implementation in `sinq_kernel.c`.
- It must remain consistent with the same quadrant convention used by `tanq` and `sincosq`.
- The direct call to `__quadmath_kernel_cosq` means the sine wrapper depends on both reduced trig kernels, not only the sine one.

## Risks
- The Inf-versus-NaN distinction depends on manually inspecting the low word after an all-ones exponent.
- Any mismatch between the reduction routine’s quadrant encoding and the switch cases would produce sign/quadrant errors rather than obvious failures.
- The small-argument fast path bypasses reduction entirely, so boundary constants are numerically important.

## Test/Build Signals
- Build signal: should compile cleanly if quadmath kernel prototypes and bit macros are available.
- Functional signal: tests should cover `pi/4` boundary behavior, all four reduced quadrants, infinities with `errno`, and NaN passthrough.
- Differential signal: `sinq(x)` should match the sine output from `sincosq(x, ...)` across a broad reduced and unreduced input set.
