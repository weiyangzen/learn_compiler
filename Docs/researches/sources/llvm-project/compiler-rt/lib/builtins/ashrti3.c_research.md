# Research: sources/llvm-project/compiler-rt/lib/builtins/ashrti3.c

## Purpose
Implements compiler-rt 128-bit arithmetic right shift support.

## Important APIs/Data Structures
Exports `__ashrti3`. The implementation uses word-pair unions from `int_lib.h` to split and recombine the wide integer.

## Control Flow
The function computes the half-width in bits, branches on whether the shift crosses the low/high word boundary, handles a zero shift as a direct return, and combines shifted high/low pieces into the result. Arithmetic right shifts sign-fill the high word.

## Dependencies
Includes `int_lib.h`. 128-bit variants are compiled only under `CRT_HAS_128BIT`; 64-bit ARM builds may also expose AEABI aliases.

## Integration Points
These helpers satisfy compiler-generated calls when the target cannot inline wide integer shifts directly.

## Risks
Risks are shift counts at the word boundary, implementation-defined signed right-shift assumptions for arithmetic shifts, and keeping AEABI aliases consistent on ARM EABI.

## Test/Build Signals
Build signals are C compilation with and without 128-bit support. Runtime tests should cover shifts by zero, one, half-width minus one, half-width, full-width minus one, and negative high-word arithmetic right shifts.

## Source Notes
This report is based on the listed file only. The file has 41 source lines. Exported or macro-level symbols detected here: `__ashrti3`. Includes detected here: `int_lib.h`.
