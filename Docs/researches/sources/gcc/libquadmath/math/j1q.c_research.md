# Research: sources/gcc/libquadmath/math/j1q.c

## Purpose
Implements the quad-precision Bessel functions `j1q` and `y1q`, mirroring the `j0q` strategy but with order-one phase shifts and small-argument behavior.

## Important APIs/Data Structures
- `__float128 j1q(__float128 x)` and `__float128 y1q(__float128 x)`: exported order-one Bessel functions.
- Static helpers `neval` and `deval`.
- Large local coefficient tables `J0_*`, `P*`, `Q*`, `Y0_*` and constants `ONEOSQPI`, `TWOOPI`.
- Uses `sincosq`, `cosq`, `sqrtq`, `logq`, `fabsq`, `finiteq`, and `math_check_force_underflow`.

## Control Flow
- `j1q` special-cases NaN/Inf/zero, then for tiny `|x|` returns `x/2` with explicit underflow and `errno` handling.
- On `|x| <= 2`, it evaluates a polynomial/rational approximation for the regular order-one series.
- For large inputs it uses the `x - 3pi/4` phase form, with cancellation-resistant sine/cosine recombination and interval-specific asymptotic corrections indexed by `1/x`.
- `y1q` rejects nonpositive inputs, uses `-2/(pi*x)` for extremely small positives, uses a `log(x) * j1q(x)` correction on `[0,2]`, and otherwise follows the same asymptotic template.

## Dependencies
- Includes `quadmath-imp.h`.
- Calls `logq`, `sqrtq`, `sincosq`, `cosq`, `fabsq`, `finiteq`, `isinfq`, and recursively `j1q` from `y1q`.

## Integration Points
- Supplies the order-one base cases required by `jnq` and `ynq`.
- Shares the same coefficient-table style and asymptotic pattern as `j0q`, so both files form one approximation family.

## Risks
- Tiny-input handling includes explicit `errno = ERANGE`; removing it would change observable libquadmath behavior.
- The many asymptotic tables are tightly tied to interval boundaries in `1/x`.

## Test/Build Signals
- The file contains numerous published peak relative-error figures and a peak relative-error claim for `y1`.
- Tests should stress tiny inputs, nonpositive domain handling for `y1q`, the `|x| = 2` region, and large oscillatory inputs.
