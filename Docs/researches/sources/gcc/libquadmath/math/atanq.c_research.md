# Research: sources/gcc/libquadmath/math/atanq.c

## Purpose
Implements quad-precision arctangent `atanq` using argument reduction to a small interval plus a rational approximation and a precomputed arctangent table.

## Important APIs/Data Structures
- Public API: `__float128 atanq(__float128 x)`.
- Representation helper: `ieee854_float128`.
- Static data: `atantbl[84]` for `atan(k/8)` anchors and rational coefficients `p0..p4`, `q0..q4`.
- Helpers: `math_check_force_underflow`.

## Control Flow
The function first extracts sign and detects NaN/Inf, returning `±pi/2` for infinities. Tiny values are returned directly after underflow/inexact handling; huge finite magnitudes are saturated to `±pi/2`. For ordinary values it reflects negative inputs, chooses either the reciprocal reduction for `x >= 10.25` or the nearest `k/8` table anchor otherwise, computes the reduced tangent argument `t`, evaluates `t + t^3 P(t^2)/Q(t^2)`, adds the table angle, and reapplies sign.

## Dependencies
Depends on `quadmath-imp.h` for IEEE-128 access and helper macros; otherwise it is mostly self-contained through its local tables.

## Integration Points
`atanq` is called by `atan2q`, which in turn feeds many complex functions. Its table-driven design makes it one of the foundational angle kernels for the quadmath stack.

## Risks
The reduction strategy assumes exact enough table anchors and stable cancellation in `(x-u)/(1+x*u)`. Any table corruption or wrong threshold constant would affect `atan2q` and downstream complex branch logic.

## Test/Build Signals
Accuracy comments document expected error bounds, but no runtime tests are included. Build success depends mainly on correct constant emission and IEEE-128 support; runtime exception behavior is minimal aside from tiny-input underflow/inexact handling.
