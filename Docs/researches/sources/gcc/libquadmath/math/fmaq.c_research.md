# Research: sources/gcc/libquadmath/math/fmaq.c

## Purpose
Implements quad-precision fused multiply-add semantics for `fmaq(x, y, z)`, with explicit handling for NaNs, infinities, overflow, underflow, and correct IEEE rounding behavior.

## Important APIs/Data Structures
- `__float128 fmaq(__float128 x, __float128 y, __float128 z)`: exported entry point.
- `ieee854_float128`: union used to inspect and adjust sign, exponent, and mantissa fields directly.
- Floating-point environment APIs: `feholdexcept`, `fesetround`, `feclearexcept`, `fetestexcept`, `feupdateenv`.
- `math_force_eval` and `math_opt_barrier`: force exception behavior and prevent unwanted reordering.

## Control Flow
- Fast-path guards handle infinities, NaNs, zero multiplicands, certain guaranteed overflow cases, and tiny products whose exact magnitude does not affect the final rounded result.
- The function rescales operands when exponent ranges would otherwise cause double-rounding or spurious overflow/underflow during the internal algorithm.
- It computes `x * y` as `m1 + m2` using Dekker splitting, then combines `z + m1` as `a1 + a2` using Knuth-style error recovery.
- It temporarily switches to round-to-nearest, then uses round-to-zero plus "round to odd" style sticky-bit synthesis on the residual term before recombining and undoing any scaling adjustment.

## Dependencies
- Relies on `quadmath-imp.h` for `ieee854_float128`, `FLT128_*` constants, and math helper macros.
- Uses `FE_*` and `fenv_t` facilities from the platform floating-point environment.

## Integration Points
- Supplies the quadmath `fma` primitive that higher-level libquadmath users expect to be single-rounded.
- Assumes the runtime honors floating-point environment changes and exception flags consistently.

## Risks
- Highly sensitive to compiler scheduling, temporary precision, and exact `fenv` behavior.
- The rescaling and sticky-bit logic is subtle; small refactors can break exception timing or zero-sign rules.

## Test/Build Signals
- The file comment cites the rounding-to-odd method from Boldo and Melquiond, signaling this implementation is accuracy-driven rather than a thin wrapper.
- Source paths explicitly force underflow and inspect `FE_INEXACT`, so tests should cover NaN/Inf handling, exact zero sign, overflow, underflow, and alternate rounding modes.
