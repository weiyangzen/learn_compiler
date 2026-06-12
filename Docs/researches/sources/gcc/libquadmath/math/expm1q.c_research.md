# Research: sources/gcc/libquadmath/math/expm1q.c

## Purpose
Implements quad-precision `expm1q`, computing `e^x - 1` accurately for small `x` where direct subtraction from `expq(x)` would lose precision.

## Important APIs/Data Structures
- Public API: `__float128 expm1q(__float128 x)`.
- Representation helper: `ieee854_float128`.
- Static rational-approximation coefficients: `P0..P7`, `Q0..Q7`.
- Dependencies: `expq`, `floorq`, `ldexpq`, `fabsq`, `math_check_force_underflow`, `math_force_eval`.
- Constants: split `ln2` as `C1`, `C2`, plus `minarg`, `big`.

## Control Flow
The function first classifies specials, using plain `expq(x)` for sufficiently large positive inputs and returning `-1` for negative infinity. Very negative arguments saturate to `-1`, and tiny magnitudes return `x` directly after underflow handling. For ordinary values it reduces `x` as `k*ln2 + remainder`, approximates `exp(remainder)-1` with a rational polynomial, reconstructs `2^k*(qx+1)-1`, and returns the result without the catastrophic cancellation of `expq(x)-1`.

## Dependencies
Requires `quadmath-imp.h`, `floorq`, `ldexpq`, and `expq`.

## Integration Points
`expm1q` is used directly by `coshq` in its small-argument path. It is a standard accuracy-oriented companion to `expq` in the libquadmath API.

## Risks
The split-`ln2` reduction and reconstruction math are sensitive to coefficient and threshold accuracy. Since the purpose is precision near zero, even small implementation drift can erase the main value of the function.

## Test/Build Signals
Comments provide expected error characteristics, but there are no embedded tests. Build requires `expq`, `floorq`, and `ldexpq`; runtime signals include correct handling of tiny inputs and saturation at extreme negative values.
