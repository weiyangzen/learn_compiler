# Research: sources/gcc/libquadmath/math/isinfq.c

## Purpose
Implements a branchless quad-precision infinity classifier returning `1` for `+Inf`, `-1` for `-Inf`, and `0` otherwise.

## Important APIs/Data Structures
- `int isinfq(__float128 x)`: exported classification routine.
- `GET_FLT128_WORDS64`: extracts the 64-bit high and low halves.

## Control Flow
- Reads the raw words of `x`.
- Combines the low word with a masked high-word exponent comparison so any non-infinite payload sets a nonzero bit pattern.
- Uses arithmetic and shifts to synthesize the final `-1/0/1` result without branches.

## Dependencies
- Includes `quadmath-imp.h`.
- Assumes the GCC/target integer shift semantics used by the classic NetBSD-derived implementation.

## Integration Points
- Shared by other libquadmath code that needs a cheap infinity test without calling generic libc helpers.
- Helps keep classification logic consistent with the project’s IEEE-128 layout macros.

## Risks
- Branchless bit tricks are compact but not self-explanatory; portability depends on the exact word layout and signed-shift behavior.
- A layout mismatch in `GET_FLT128_WORDS64` would silently misclassify values.

## Test/Build Signals
- The header comment explicitly says "no branching" and the file is marked public domain / NetBSD-derived.
- Tests should validate `+Inf`, `-Inf`, NaNs, zeros, and ordinary finite values.
