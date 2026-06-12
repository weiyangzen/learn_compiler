# Research: sources/gcc/libquadmath/math/acoshq.c

## Purpose
Implements quad-precision inverse hyperbolic cosine `acoshq`, using region-specific formulas to keep accuracy and avoid avoidable cancellation.

## Important APIs/Data Structures
- Public API: `__float128 acoshq(__float128 x)`.
- Bit inspection helpers: `GET_FLT128_WORDS64`.
- Math dependencies: `logq`, `log1pq`, `sqrtq`.
- Local constants: `one`, `ln2`.

## Control Flow
The function classifies `x` by exponent/mantissa bits. It returns NaN for `x < 1`, `x + x` for NaN/Inf inputs, `0` for exactly `1`, `logq(x)+ln2` for very large inputs, `logq(2*x - 1/(x+sqrt(x*x-1)))` for `x > 2`, and `log1pq(t + sqrt(2*t+t*t))` with `t=x-1` for `1 < x < 2`.

## Dependencies
Depends on `quadmath-imp.h` for type macros and quad helpers, plus the core logarithm and square-root implementations elsewhere in `libquadmath`.

## Integration Points
This is a leaf real-math entry point exported by `libquadmath`. Its numerical behavior relies on correctness of `logq`, `log1pq`, and `sqrtq`, and it contributes to any front-end or runtime code that uses C99 quad-precision transcendental APIs.

## Risks
Branch thresholds are encoded as raw IEEE-128 bit constants, so representation assumptions are critical. The main numerical risks are cancellation near `x=1` and overflow in `x*x`, which the region split is explicitly trying to avoid.

## Test/Build Signals
No self-tests are embedded. Build success requires the quad helpers/macros and linked logarithm/square-root routines; runtime signals are NaN generation for domain errors and standard propagation for NaN/Inf inputs.
