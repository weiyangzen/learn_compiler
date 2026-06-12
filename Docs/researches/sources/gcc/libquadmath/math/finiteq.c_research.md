# Research: sources/gcc/libquadmath/math/finiteq.c

## Purpose
Implements the `finiteq` predicate for quad precision using a branchless exponent check.

## Important APIs/Data Structures
- Public API: `int finiteq(__float128 x)`.
- Bit helper: `GET_FLT128_MSW64`.

## Control Flow
The function extracts the most-significant word, masks the exponent bits, subtracts the all-ones exponent pattern, and returns the top bit of the result. This yields `1` for finite numbers and `0` for infinities or NaNs without explicit branching.

## Dependencies
Depends on `quadmath-imp.h` and the IEEE-128 exponent layout.

## Integration Points
This predicate is used by functions such as `cbrtq`, `ctanhq`, and `ctanq` to gate special-value handling efficiently.

## Risks
Representation coupling is the main risk. Because the implementation is intentionally branchless and bit-level, it is less self-documenting than a classify-based version.

## Test/Build Signals
No local tests. Successful compilation indicates the bit macros are available; runtime correctness is indirectly exercised by many higher-level callers.
