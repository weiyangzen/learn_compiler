# Research: sources/linux/arch/parisc/math-emu/sfcmp.c

## Purpose
Implements single-precision floating-point comparison and condition-bit setting for the PA-RISC software FPU.

## Important APIs/Data Structures
Exported entry point: `sgl_fcmp()`.
Key parameters: `leftptr`, `rightptr`, comparison predicate `cond`, and the shared `status` word that receives the comparison condition bit.
Important helper concepts: `Equal(cond)`, `Lessthan(cond)`, `Greaterthan(cond)`, `Unordered(cond)`, and `Exception(cond)` macros.

## Control Flow
The function copies both operands, checks whether either is a NaN or infinity, and handles signaling-NaN and unordered-comparison cases first. For non-NaN values, it compares sign bits, special-cases signed zero equality, then compares magnitudes differently for positive and negative operands.
Instead of returning a boolean result, the routine writes the architectural condition bit into the FP status state and returns either `NOEXCEPTION` or `INVALIDEXCEPTION`.

## Dependencies
Direct includes: `float.h`, `sgl_float.h`.
It depends on comparison-predicate macros and status-bit setters defined in the shared floating-point support headers.

## Integration Points
`fpudispatch.c` uses this helper when decoding comparison instructions. The caller cares about the side effect on the status word more than the numeric return value.

## Risks
Comparison semantics for NaNs and signed zeros are easy to get subtly wrong. Because the architectural predicate encoding is passed in through `cond`, the correctness of condition-bit mapping depends on external macros staying consistent with the ISA.

## Test/Build Signals
Build signal: the compare helper compiles with predicate macros available.
Behavioral signals: tests for quiet vs signaling NaNs, signed zero equality, negative ordering reversal, and condition-bit outcomes for each predicate family.
