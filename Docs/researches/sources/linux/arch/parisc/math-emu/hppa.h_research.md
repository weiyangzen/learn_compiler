# Research: sources/linux/arch/parisc/math-emu/hppa.h

## Purpose
Supplies doubleword shift macros used by PA-RISC floating-point emulation to move carry bits between adjacent 32-bit words.

## Important APIs/Data Structures
Macros: `Shiftdouble`, `Variableshiftdouble`, and `Variable_shift_double`.
These macros operate on pairs of 32-bit values and synthesize a shifted combined result in a destination lvalue.

## Control Flow
There is no runtime function flow; callers expand the macros inline. The macros join two words, shift across the word boundary, and return the merged result, with one variant special-casing a zero shift amount.

## Dependencies
No direct includes. Callers must provide integer lvalues and respect the documented assumption that shift amounts are between 0 and 32, usually excluding endpoints.

## Integration Points
`sgl_float.h` uses these helpers for operations like `Sgl_leftshiftby1_withextent` and `Sgl_rightshiftby1_withextent`. They are part of the low-level bit-manipulation substrate for normalization, alignment, multiply, divide, and fused arithmetic paths.

## Risks
Shift-by-width bugs are easy to introduce if callers violate the amount constraints. Because the macros are untyped and side-effect-prone, misuse can create undefined behavior or duplicate evaluation bugs.

## Test/Build Signals
Build signal: successful expansion in the format helper headers and arithmetic sources.
Behavioral signals: correct carry propagation in extended-precision alignment and normalization code, especially around 1-bit and variable-count shifts.
