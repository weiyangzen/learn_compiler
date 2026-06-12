# Research: sources/gcc/libquadmath/math/atanhq.c

## Purpose
Implements quad-precision inverse hyperbolic tangent `atanhq`, with explicit domain checks for `|x| >= 1` and magnitude-sensitive logarithmic formulas inside the domain.

## Important APIs/Data Structures
- Public API: `__float128 atanhq(__float128 x)`.
- Representation helper: `ieee854_float128` and `words32`.
- Dependencies: `log1pq`, `math_check_force_underflow`.
- Local constants: `one`, `zero`, `huge`.

## Control Flow
The function normalizes to `|x|` while preserving the original sign word. It returns signed infinity for exactly `±1`, NaN for `|x| > 1` or invalid specials, returns tiny `x` after forcing underflow for very small magnitudes, uses `0.5*log1pq(2x + 2x*x/(1-x))` for `|x| < 0.5`, and `0.5*log1pq((2x)/(1-x))` otherwise, restoring the original sign at the end.

## Dependencies
Uses `quadmath-imp.h` for floating-point layout helpers and relies on `log1pq` plus underflow-status support.

## Integration Points
This is a direct real-math export. Its domain and sign behavior mirrors the complex `catanhq` implementation, which uses related formulas but adds branch-cut logic.

## Risks
The function is short but sensitive to exact threshold constants and special-case classification. Inputs near `|x| = 1` are numerically and semantically delicate because both overflow-like growth and invalid-domain behavior meet there.

## Test/Build Signals
No standalone tests are embedded. Build depends on `log1pq` and quad helper support; runtime observables are forced underflow for tiny inputs and explicit NaN/Inf generation at the domain boundary.
