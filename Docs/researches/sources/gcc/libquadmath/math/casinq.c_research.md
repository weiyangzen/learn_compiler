# Research: sources/gcc/libquadmath/math/casinq.c

## Purpose
Implements complex quad-precision arc-sine `casinq` mainly by converting the problem into complex inverse hyperbolic sine.

## Important APIs/Data Structures
- Public API: `__complex128 casinq(__complex128 x)`.
- Special-value helpers: `isnanq`, `isinfq`, `copysignq`, `nanq`.
- Dependency: `casinhq`.

## Control Flow
If either component is NaN, the function handles three special subcases: purely imaginary zero-real inputs, infinite components, and generic NaN combinations. For ordinary inputs it constructs `y = -Im(x) + i Re(x)`, calls `casinhq(y)`, and maps back with `asin(z) = Im(casinh(i z)) - i Re(casinh(i z))`.

## Dependencies
Uses `quadmath-imp.h` and depends directly on `casinhq` for all non-special numerical work.

## Integration Points
This is both a public API and a dependency of `cacosq`. Its transformation-based implementation means any behavior change in `casinhq` propagates here automatically.

## Risks
The code is compact, so the dominant risk is semantic rather than algorithmic: preserving correct NaN/Inf conventions and branch signs after the rotation/unrotation transform.

## Test/Build Signals
No local tests exist. Build requires `casinhq`; runtime observables are the explicit NaN/Inf branches and whatever exceptions are raised by the delegated path.
