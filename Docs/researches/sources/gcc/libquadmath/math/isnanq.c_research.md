# Research: sources/gcc/libquadmath/math/isnanq.c

## Purpose
Implements a branchless NaN test for `__float128`.

## Important APIs/Data Structures
- `int isnanq(__float128 x)`: exported predicate.
- `GET_FLT128_WORDS64`: extracts the raw high and low words.

## Control Flow
- Clears the sign bit from the high word.
- Folds any nonzero low-word payload into the high-word test.
- Subtracts the resulting magnitude from the infinity encoding and uses the sign bit of the subtraction result to classify NaNs.

## Dependencies
- Includes `quadmath-imp.h`.

## Integration Points
- Used by small wrapper routines such as `fmaxq` and `fminq`.
- Provides a local classifier that avoids dependency on generic libc `isnanl` behavior for quad values.

## Risks
- The implementation is concise but opaque; edits can easily break NaN payload detection.
- Correctness depends on IEEE-128 encoding assumptions embedded in the constants.

## Test/Build Signals
- The file comment states the intended branchless contract.
- Tests should include quiet NaNs, signaling NaNs, infinities, finite values, and signed zeros.
