# Research: sources/llvm-project/compiler-rt/lib/builtins/arm/addsf3.S

## Purpose
Implements Thumb1 single-precision software floating-point addition.

## Important APIs/Data Structures
Exports `__addsf3` and aliases `__aeabi_fadd`; constants define 23 significand bits and 32-bit representation width.

## Control Flow
Classifies zero/NaN/infinity, swaps operands by magnitude, extracts significands and exponents, aligns smaller operand with sticky bits, performs add or subtract depending on signs, normalizes, rounds to even, and returns special values as needed.

## Dependencies
Includes `../assembly.h` and calls `__clzsi2` for subtraction normalization.

## Integration Points
Used for ARM EABI single-precision soft-float addition on Thumb1-capable runtimes.

## Risks
The manual IEEE implementation depends on precise flag and register preservation behavior.

## Test/Build Signals
Tests should include cancellation, denormals, NaN propagation, infinities, signed zero, and rounding ties.
