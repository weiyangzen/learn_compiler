# Research: sources/gcc/libquadmath/math/j0q.c

## Purpose
Implements the quad-precision Bessel functions `j0q` and `y0q` using piecewise rational approximations for small inputs and asymptotic oscillatory forms for large inputs.

## Important APIs/Data Structures
- `__float128 j0q(__float128 x)` and `__float128 y0q(__float128 x)`: exported order-zero Bessel functions of the first and second kind.
- Static helpers `neval` and `deval`: Horner evaluators for numerator and denominator coefficient tables.
- Large coefficient tables `J0_*`, `P*`, `Q*`, `Y0_*`, plus constants such as `ONEOSQPI`, `TWOOPI`, and `U0`.
- Uses `sincosq`, `cosq`, `sqrtq`, `logq`, `fabsq`, and `finiteq`.

## Control Flow
- `j0q` returns simple exact values for NaN/Inf/zero, then uses a low-order polynomial/rational approximation on `|x| <= 2`.
- For larger magnitudes it computes sine/cosine combinations corresponding to the phase shift `x - pi/4`, using `cos(2x)` to avoid cancellation when `sin(x) ± cos(x)` is small.
- Very large inputs use the leading asymptotic term; intermediate large inputs choose one of many `1/x` interval-specific rational corrections.
- `y0q` handles domain errors for `x <= 0`, uses `U0 + 2/pi*log(x)` for tiny positive inputs, uses a `log(x) * j0q(x)` correction on `[0,2]`, and shares the same large-argument asymptotic structure as `j0q`.

## Dependencies
- Includes `quadmath-imp.h`.
- Calls other quadmath primitives: `logq`, `sqrtq`, `sincosq`, `cosq`, `fabsq`, `finiteq`, and recursively `j0q` from `y0q`.

## Integration Points
- Provides the order-zero base cases that `jnq` and `ynq` build on for recurrences.
- Encodes many approximation tables locally; no external coefficient source is referenced at runtime.

## Risks
- Accuracy depends on the interval partitioning over `1/x`; reordering or merging tables would need a fresh error analysis.
- The cancellation-avoidance rewrite using `cos(2x)` is easy to misunderstand but important for stability.

## Test/Build Signals
- The source documents many peak relative-error and peak absolute-error figures for specific approximation regions.
- Tests should cover tiny arguments, domain errors for `y0q`, the transition near `x = 2`, and very large oscillatory inputs where the asymptotic branches take over.
