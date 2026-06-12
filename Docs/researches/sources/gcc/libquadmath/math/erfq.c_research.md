# Research: sources/gcc/libquadmath/math/erfq.c

## Purpose
Implements quad-precision error function `erfq` and complementary error function `erfcq` using many rational approximations tuned for different magnitude ranges.

## Important APIs/Data Structures
- Public APIs: `__float128 erfq(__float128 x)` and `__float128 erfcq(__float128 x)`.
- Internal polynomial evaluators: `neval`, `deval`.
- Large static coefficient families: `TN*`, `TD*`, `RNr*`, `RDr*`, plus split constants `C13a/C13b` through `C20a/C20b`.
- Dependencies: `expq`, `fabsq`, `math_check_force_underflow`, `errno`.

## Control Flow
`erfq` handles NaN/Inf first, returns `1-erfcq(x)` for larger positive magnitudes, and otherwise uses either a low-order odd approximation for small `|x| < 0.875` or a Taylor-shifted rational approximation near `x = 1`. `erfcq` has more regions: it uses `1-erfq(x)` for very small inputs, interval-specific rational expansions centered at `0.25` through `1.125`, asymptotic `exp(-x*x-0.5625+R(1/x^2))/x` formulas for moderate/large magnitudes with segmented reciprocal ranges, and explicit underflow/saturation behavior for extreme inputs.

## Dependencies
Depends on `quadmath-imp.h`, `expq`, and the quad runtime’s underflow/error signaling behavior.

## Integration Points
This is a heavyweight special-function implementation internal to `libquadmath`. The two exported functions share tables and helper evaluators and do not appear to delegate to system libm.

## Risks
This file is coefficient-dense and region-dense, so maintenance risk is high. A wrong interval index, coefficient set, or truncated-splitting trick in the asymptotic `erfcq` path can cause large relative errors or wrong `errno` behavior.

## Test/Build Signals
Comments include target error metrics, but no runnable tests. Build success requires `expq` and the large static tables; runtime signals include forced underflow on tiny results and `errno = ERANGE` on underflowing `erfcq` branches.
