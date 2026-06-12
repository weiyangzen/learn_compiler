# Research: sources/gcc/libquadmath/math/issignalingq.c

## Purpose
Detects whether a quad-precision NaN is signaling rather than quiet.

## Important APIs/Data Structures
- `int issignalingq(__float128 x)`: exported signaling-NaN predicate.
- `GET_FLT128_WORDS64`: raw word extractor.
- Compile-time switch `HIGH_ORDER_BIT_IS_SET_FOR_SNAN`: selects which NaN-bit convention applies.

## Control Flow
- Reads the raw exponent and significand bits.
- In the `HIGH_ORDER_BIT_IS_SET_FOR_SNAN` case, it checks whether the exponent is all ones and the designated signaling bit is set.
- In the alternate layout, it toggles the quiet/signaling bit, folds the low word into the high-word significand, and performs a strict greater-than comparison against the infinity threshold.

## Dependencies
- Includes `quadmath-imp.h`.
- Depends on project configuration deciding how signaling-vs-quiet NaNs are encoded.

## Integration Points
- Used by `fmaxq`, `fminq`, `hypotq`, and special-case logic elsewhere that must preserve invalid exceptions from signaling NaNs.

## Risks
- This file is pure representation logic; any target mismatch in NaN encoding will produce systemic misclassification.
- The two-branch compile-time design means build configuration matters as much as source logic.

## Test/Build Signals
- The comments explain both IEEE-754-2008 and inverse historical signaling-bit conventions.
- Tests should be target-aware and include hand-crafted signaling and quiet NaN payloads.
