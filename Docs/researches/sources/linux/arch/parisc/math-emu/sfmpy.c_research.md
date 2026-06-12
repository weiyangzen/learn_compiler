# Research: sources/linux/arch/parisc/math-emu/sfmpy.c

## Purpose
Implements single-precision floating-point multiplication for the PA-RISC software FPU.

## Important APIs/Data Structures
Exported entry point: `sgl_fmpy()`.
Core locals: input operands, accumulator `opnd3`, result sign carrier `result`, destination exponent, and rounding state via `guardbit`, `stickybit`, `inexact`, and `is_tiny`.
The implementation uses `Sgl_*` macros for normalization, bit tests, multi-bit shift/add multiplication, and exception signaling.

## Control Flow
The routine derives the result sign, handles NaN/infinity/zero invalid combinations, computes a tentative exponent, and normalizes denormal inputs if needed. It then performs a shift-and-add multiply that examines four bits per iteration to build the product efficiently.
Once the raw product is available, the code left-justifies the mantissa, adjusts the exponent, derives guard/sticky information, rounds according to the status word, and then handles overflow, underflow, and inexact before storing the final packed value.

## Dependencies
Direct includes: `float.h`, `sgl_float.h`.
It depends on the single-format macro layer and common status/rounding helpers from the floating-point emulation framework.

## Integration Points
Used by the dispatcher for single-precision multiply instructions and conceptually paired with the fused multiply-add implementation in `fmpyfadd.c`.

## Risks
The nibble-at-a-time multiply path is compact but non-obvious. Product normalization and rounding interact with underflow detection, so regressions can affect both numeric correctness and exception behavior.

## Test/Build Signals
Build signal: compile success for the macro-heavy multiply loop.
Behavioral signals: infinity times zero invalid cases, denormal input normalization, overflow to infinity or largest finite value depending on traps, and exact vs rounded low-magnitude products.
