# Research: sources/linux/arch/parisc/math-emu/frnd.c

## Purpose
Implements floating-point round-to-integer operations for single and double precision in the PA-RISC software FPU.

## Important APIs/Data Structures
Exported entry points: `sgl_frnd()` and `dbl_frnd()`.
Key local state: source/result temporaries, unbiased exponents, and the `inexact` flag used to decide whether to raise `INEXACTEXCEPTION` or just set sticky status bits.
The file depends on single/double format macros and conversion-related rounding helpers from `cnv_float.h`.

## Control Flow
Each function copies the source operand, checks for NaN or infinity, and quiets signaling NaNs if traps are masked. If the exponent already indicates an integral value, the source is returned unchanged.
Otherwise the routine either shifts out fractional bits from a normalized finite value or handles the sub-unit case separately, rounds according to the emulated rounding mode, reconstructs the exponent/mantissa pair, stores the result, and reports inexactness via trap or sticky flag.

## Dependencies
Direct includes: `float.h`, `sgl_float.h`, `dbl_float.h`, `cnv_float.h`.
It relies on shared rounding-mode and trap-enable macros, plus format helpers for hidden-bit management and fractional-bit tests.

## Integration Points
`fpudispatch.c` calls these functions from `decode_0c()` for the `FRND` suboperation. They consume and update the common software FPU status word and write directly into the emulated destination register slots.

## Risks
Round-to-integer correctness depends on subtle round-bit and sticky-bit tests, especially for negative values and halfway cases. The single and double implementations are structurally parallel, so a bug fix must usually be mirrored across both paths.

## Test/Build Signals
Build signal: compile success for both single and double paths with conversion helper macros in scope.
Behavioral signals: tests for `ROUNDPLUS`, `ROUNDMINUS`, and `ROUNDNEAREST`, especially for fractional boundary values, denormals, NaNs, infinities, and inexact-trap behavior.
