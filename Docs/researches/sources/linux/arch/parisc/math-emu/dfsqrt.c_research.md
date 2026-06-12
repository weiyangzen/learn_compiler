# Research: sources/linux/arch/parisc/math-emu/dfsqrt.c

## Purpose
- Emulates double-precision square root for trapped PA-RISC floating-point instructions.
- Handles NaN, infinity, negative-input invalid operations, exact and inexact roots, and final rounding.

## Important APIs/Data Structures
- `dbl_fsqrt(dbl_floating_point *srcptr, unsigned int *_nullptr, dbl_floating_point *dstptr, unsigned int *status)` is the only API.
- Uses `newbitp1/newbitp2` and `sump1/sump2` as the state for the digit-by-digit root-construction algorithm.
- Reads and writes sign/exponent/mantissa fields through `Dbl_*` macros from `dbl_float.h`.
- `guardbit` tracks the final lost bit used for nearest-rounding when the root is inexact.

## Control Flow
- The function first classifies the source operand: signaling NaNs are quieted or trapped, positive infinity is returned unchanged, zero is returned unchanged, and negative finite inputs produce invalid exceptions plus a quiet NaN.
- It normalizes the operand and records whether the exponent is even, because odd and even exponents require different mantissa alignment before root extraction.
- The core loop is a digit-by-digit square-root algorithm: it tries adding the trial bit into the partial result, accepts it if the trial sum does not exceed the current remainder, and shifts both the trial bit and the remainder each iteration.
- After the loop it adjusts the result if the exponent pre-shifted the mantissa, then handles the inexact case by deriving a guard bit, shifting the partial root, and rounding based on the active rounding mode.
- It finally rebuilds the encoded exponent as half the original unbiased exponent and returns either success or `INEXACTEXCEPTION`.

## Dependencies
- Includes `float.h` and `dbl_float.h`.
- Relies on compare, add, subtract, shift, increment, and NaN-construction macros from the shared double-format header.

## Integration Points
- Serves as the double square-root opcode handler within the math emulator dispatch table.
- Shares status flag and exception return conventions with the other arithmetic handlers.

## Risks
- The digit-by-digit root algorithm is compact and lightly commented; maintenance risk is high because the correctness argument is mostly implicit.
- Negative zero versus negative finite input semantics depend on the early zero check occurring before the negative-input invalid path.
- Inexact rounding uses a simplified assumption that sticky information is always true once a remainder remains, so any algorithmic change must preserve that property.

## Test/Build Signals
- Build signal is successful compilation of the sqrt handler with its old-style comments and macro-heavy code.
- Runtime confirmation comes from correct roots for exact squares, inexact roots, negative inputs, and infinity/NaN cases.
- Regressions would show up as off-by-one ulp sqrt results or incorrect invalid exceptions for negative operands.
