# Research: sources/linux/arch/parisc/math-emu/sfsub.c

## Purpose
Implements single-precision floating-point subtraction for the PA-RISC software FPU.

## Important APIs/Data Structures
Exported entry point: `sgl_fsub()`.
Key state mirrors `sfadd.c`: left/right operands, `extent` for aligned low bits, exponent-difference tracking, saved sign information, and `inexact`/`underflowtrap` status.
Arithmetic and classification are performed through `Sgl_*` macros from the shared single-format helper layer.

## Control Flow
The routine starts with NaN/infinity handling, including the invalid same-signed-infinity subtraction case. For finite values it compares magnitudes, may swap operands so the larger magnitude is on the left, and flips the sign bookkeeping when the swap changes the mathematical result sign.
The rest of the flow parallels addition: zero and denormal fast paths, exponent alignment, add-vs-subtract selection based on operand signs, normalization of carries or cancellations, rounding, and final underflow/overflow/inexact reporting.

## Dependencies
Direct includes: `float.h`, `sgl_float.h`.
It depends on the shared status-word macros and on the same single-format helpers used by addition.

## Integration Points
Used by the dispatcher for single-precision subtraction instructions. Together with `sfadd.c`, it supplies the basic binary arithmetic needed by more complex decode paths.

## Risks
Subtraction correctness hinges on sign bookkeeping, especially after operand swapping and in signed-zero results. Because the code duplicates much of `sfadd.c` with sign inversions, divergence between the two implementations is a maintenance hazard.

## Test/Build Signals
Build signal: successful compilation with no missing single-format helpers.
Behavioral signals: same-signed infinity invalid cases, exact cancellation to signed zero, denormal subtraction, and rounding/underflow behavior near zero.
