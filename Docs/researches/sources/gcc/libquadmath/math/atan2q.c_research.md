# Research: sources/gcc/libquadmath/math/atan2q.c

## Purpose
Implements quad-precision `atan2q`, returning the argument of `(x,y)` with explicit handling for signed zero, infinities, and NaNs.

## Important APIs/Data Structures
- Public API: `__float128 atan2q(__float128 y, __float128 x)`.
- Bit extraction macros: `GET_FLT128_WORDS64`, `GET_FLT128_MSW64`, `GET_FLT128_LSW64`, `SET_FLT128_MSW64`.
- Dependencies: `atanq`, `fabsq`.
- Local constants: `pi_o_4`, `pi_o_2`, `pi`, `pi_lo`, `tiny`.

## Control Flow
The function classifies `x` and `y` by raw IEEE-128 bits. It returns NaN for NaN operands, delegates to `atanq(y)` for `x == 1`, dispatches explicit signed-angle constants for all zero/infinite combinations, and otherwise computes `z = atanq(fabs(y/x))` unless the exponent difference proves the ratio is effectively huge or tiny. A final quadrant switch on the sign bits converts the first-quadrant angle into the correct signed result.

## Dependencies
Depends on `quadmath-imp.h` for representation macros and on `atanq`/`fabsq` for the core reduced-angle path.

## Integration Points
`atan2q` is used directly by higher-level complex functions such as `cargq`, `clogq`, `clog10q`, `catanq`, and `catanhq`. Its signed-zero and infinity semantics are part of the observable complex-branch-cut behavior elsewhere.

## Risks
The implementation is tightly coupled to IEEE-128 encoding and exact special-case semantics. Small mistakes in the quadrant map or `pi_lo` correction would surface as branch-cut regressions across multiple complex functions.

## Test/Build Signals
No inline tests are present. Build requires the quad bit macros and `atanq`; runtime signals come from domain propagation on NaNs/Infs and from the signed-zero preserving return paths.
