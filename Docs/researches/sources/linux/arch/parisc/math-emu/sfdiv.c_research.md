# Research: sources/linux/arch/parisc/math-emu/sfdiv.c

## Purpose
Implements single-precision floating-point division in the PA-RISC software FPU.

## Important APIs/Data Structures
Exported entry point: `sgl_fdiv()`.
Important locals: normalized operands `opnd1`/`opnd2`, quotient accumulator `opnd3`, destination exponent `dest_exponent`, and the `guardbit`/`stickybit`/`inexact` trio used for rounding and exception reporting.
The file uses `Sgl_*` helpers for operand classification, normalization, non-restoring division steps, and result packing.

## Control Flow
The routine computes the result sign first, then handles NaNs, infinities, divide-by-zero, and zero dividend cases. For finite inputs it normalizes both operands, derives the result exponent, and performs a non-restoring divide loop that builds the quotient mantissa bit by bit.
After quotient generation, it determines guard/sticky state, rounds according to the emulated rounding mode, then executes overflow/underflow/inexact handling before storing the packed result.

## Dependencies
Direct includes: `float.h`, `sgl_float.h`.
It depends on shared status macros for traps and sticky flags and on single-format normalization and bit-test helpers.

## Integration Points
The dispatcher calls this routine for single-precision divide opcodes. It contributes one of the core IEEE arithmetic behaviors behind PARISC FP assist emulation.

## Risks
Division combines special-case semantics with an iterative quotient algorithm, so bugs can hide in either path. The non-restoring loop, denormal normalization, and final rounding boundary are the most fragile areas.

## Test/Build Signals
Build signal: successful compile of the iterative division loop and its macro helpers.
Behavioral signals: divide-by-zero traps, zero/infinity corner cases, denormal operands, exact vs inexact quotients, and underflow near the minimum normal range.
