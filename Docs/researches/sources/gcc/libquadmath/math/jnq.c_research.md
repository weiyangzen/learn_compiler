# Research: sources/gcc/libquadmath/math/jnq.c

## Purpose
Implements arbitrary-order quad-precision Bessel functions `jnq` and `ynq` by combining special cases, asymptotic formulas, and forward or backward recurrences.

## Important APIs/Data Structures
- `__float128 jnq(int n, __float128 x)` and `__float128 ynq(int n, __float128 x)`: exported arbitrary-order routines.
- Base-function dependencies `j0q`, `j1q`, `y0q`, `y1q`.
- Local constants `invsqrtpi`, `two`, `one`, `zero` and direct use of `ieee854_float128` word fields.

## Control Flow
- `jnq` normalizes negative-order and negative-argument symmetry first, then dispatches `n == 0` and `n == 1` to `j0q` and `j1q`.
- When `n <= x`, it uses forward recurrence, with a very-large-`x` asymptotic shortcut based on `sincosq`.
- When `n > x`, it either uses the first Taylor term for tiny `x` or computes a continued fraction for `J(n,x)/J(n-1,x)` and runs backward recurrence, scaling intermediate values when needed.
- `ynq` handles nonpositive-domain errors first, dispatches low orders to `y0q` and `y1q`, then always uses forward recurrence except for a large-`x` asymptotic shortcut.
- Both functions post-process overflow/underflow outcomes with `errno`, finite checks, and sign corrections.

## Dependencies
- Includes `quadmath-imp.h`.
- Calls `j0q`, `j1q`, `y0q`, `y1q`, `sincosq`, `sqrtq`, `logq`, `fabsq`, `finiteq`, `copysignq`, and `math_check_force_underflow`.

## Integration Points
- This file is the recurrence layer that sits on top of the order-zero and order-one implementations.
- The rest of quadmath can use arbitrary-order Bessel functions without knowing which asymptotic or recurrence regime was selected.

## Risks
- The backward-recurrence path is numerically delicate and includes manual scaling to avoid spurious overflow.
- Error handling mixes mathematical asymptotics, recurrence stability, and libm-visible side effects such as `errno`.

## Test/Build Signals
- Comments explain the algorithm selection rules and note likely underflow regions.
- Tests should vary `n` relative to `x`, cover negative orders, tiny `x`, huge `x`, and domain errors for `ynq`.
