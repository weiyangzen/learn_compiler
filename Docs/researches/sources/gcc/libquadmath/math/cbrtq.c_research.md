# Research: sources/gcc/libquadmath/math/cbrtq.c

## Purpose
Implements quad-precision cube root `cbrtq` using exponent extraction, a low-degree mantissa approximation, and three Newton iterations.

## Important APIs/Data Structures
- Public API: `__float128 cbrtq(__float128 x)`.
- Dependencies: `finiteq`, `frexpq`, `ldexpq`.
- Static constants: cube-root scalers `CBRT2`, `CBRT4`, `CBRT2I`, `CBRT4I`.

## Control Flow
The function first returns `x+x` for non-finite inputs and preserves signed zero directly. It records and strips the sign, decomposes `x` into mantissa/exponent with `frexpq`, applies a polynomial approximation on the mantissa in `[0.5,1)`, adjusts by the exponent modulo 3 using precomputed cube-root factors, rescales with `ldexpq`, then performs three Newton refinement steps before restoring the sign.

## Dependencies
Relies on core real helpers from `quadmath-imp.h` and on `finiteq`, `frexpq`, and `ldexpq` being available in the libquadmath build.

## Integration Points
This is a self-contained real function but benefits from `finiteq` as an internal predicate. It is representative of the Cephes-derived numeric kernels carried inside libquadmath rather than a thin wrapper over system libm.

## Risks
Accuracy depends on the initial polynomial and on the exponent-remapping logic for negative exponents. Since the method uses iterative refinement, any issue in the seed or rescaling can propagate into slow convergence or wrong rounding.

## Test/Build Signals
Comments include expected relative-error metrics, but the file has no executable tests. Build success depends on the supporting decomposition/scaling functions; runtime special handling is limited to non-finite and zero fast paths.
