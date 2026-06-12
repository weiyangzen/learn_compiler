# Research: sources/gcc/libquadmath/math/logq.c

## Purpose
Implements the natural logarithm for quad precision using a lookup-table reduction plus a polynomial for `log(1+z)`.

## Important APIs/Data Structures
- `__float128 logq(__float128 x)`: exported natural log.
- Lookup table `logtbl[92]` stores precomputed `log(t) - (t - 1)` values.
- Coefficients `l3` through `l15` drive the local series expansion.
- Split constants `ln2a` and `ln2b`, plus `frexpq`-reduced mantissa/exponent state carried in `ieee854_float128`.

## Control Flow
- Handles zero, negative, and non-finite arguments first using standard libm return idioms.
- Uses `frexpq` to reduce `x` to a mantissa/exponent pair, then picks a nearby table point `t` based on high significand bits.
- For inputs extremely close to 1, it disables the lookup-table reduction to avoid cancellation and uses `z = x - 1` directly.
- Otherwise it forms `z = u/t - 1`, evaluates the local series in `z`, and combines the series correction, lookup-table term, `(t - 1)`, and exponent contribution via split `ln(2)` constants.

## Dependencies
- Includes `quadmath-imp.h`.
- Calls `frexpq`.

## Integration Points
- Acts as a core transcendental dependency for `log1pq`, `lgammaq`, `j0q`, `j1q`, and other files that need `logq`.
- Uses a lookup-table design unlike `log2q` and `log10q`, so it is the primary natural-log implementation in this subset.

## Risks
- Accuracy near 1 depends on the explicit bypass of the table path.
- The table index math is tied to exact significand-bit layout and could break if the representation assumptions change.

## Test/Build Signals
- The header records relative-error measurements and a peak relative-error claim.
- Tests should cover values near 1, powers of two, subnormals, negative inputs, zero, and non-finite values, with extra attention to the lookup-table boundary regions.
