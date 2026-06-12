# Research: sources/gcc/libquadmath/math/copysignq.c

## Purpose
Implements quad-precision `copysignq`, transferring the sign bit of one `__float128` to the magnitude of another.

## Important APIs/Data Structures
- Public API: `__float128 copysignq(__float128 x, __float128 y)`.
- Bit helpers: `GET_FLT128_MSW64`, `SET_FLT128_MSW64`.

## Control Flow
The function extracts the most-significant words of both operands, clears the sign bit from `x`, ORs in the sign bit from `y`, writes the modified word back to `x`, and returns it. There are no branches.

## Dependencies
Depends only on `quadmath-imp.h` and the assumed IEEE-128 sign-bit position.

## Integration Points
This is a foundational primitive used throughout the complex and real math files for signed-zero and sign-restoration behavior, including `casinhq`, `cacoshq`, `cexpq`, `ctanq`, and many others.

## Risks
Low-level correctness depends entirely on representation assumptions. If the IEEE-128 layout macros change or a nonstandard format slips through configuration, this function would silently mis-handle signs everywhere it is used.

## Test/Build Signals
No tests are embedded. Build success indicates the bit macros compile; widespread downstream usage means regressions here would have broad runtime impact.
