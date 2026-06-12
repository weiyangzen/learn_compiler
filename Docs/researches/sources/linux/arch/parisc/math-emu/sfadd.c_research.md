# Research: sources/linux/arch/parisc/math-emu/sfadd.c

## Purpose
Implements single-precision floating-point addition for the PA-RISC software FPU.

## Important APIs/Data Structures
Exported entry point: `sgl_fadd()`.
Key local state: operand words `left` and `right`, alignment scratch `extent`, exponent trackers, sign/magnitude comparison temporaries, and the `inexact`/`underflowtrap` state that drives exception returns.
Most arithmetic is expressed through `sgl_float.h` macros for exponent extraction, normalization, sign handling, shifts, and result packing.

## Control Flow
The routine begins with NaN/infinity handling, including opposite-signed infinity invalid cases and signaling-NaN quieting. For finite inputs it compares magnitudes, swaps operands so the larger magnitude is on the left, then separates denormal/zero handling from the general normalized path.
The main path aligns the smaller operand by exponent difference, chooses add or subtract based on sign difference, normalizes cancellation or carry-out results, rounds with guard/sticky information, and finally raises or records underflow/overflow/inexact as required by the emulated status word.

## Dependencies
Direct includes: `float.h`, `sgl_float.h`.
It depends on global status macros for rounding mode, trap enables, and sticky flags, plus the single-format bitfield helpers.

## Integration Points
`decode_0e()` or related dispatcher logic in `fpudispatch.c` uses this routine for single-precision add instructions. The function writes back to the emulated register file and returns exception codes that the dispatcher can propagate.

## Risks
Addition and subtraction share a large amount of intertwined logic, especially around denormals and signed zero rules. Bugs tend to appear in exact-cancellation cases, exponent-difference alignment, and underflow normalization.

## Test/Build Signals
Build signal: standalone compilation with the single-format macro layer.
Behavioral signals: coverage for zero-sign rules, denormal plus normal inputs, opposite-signed equal magnitudes, overflow, underflow, and rounding-mode differences.
