# Research: sources/linux/arch/m68k/math-emu/fp_log.h

## Purpose
This header declares the logarithmic, exponential, square-root, and exponent/mantissa query helpers implemented in `fp_log.c` for the floating-point emulator.

## Important APIs/Data Structures
The declared APIs are `fp_fsqrt`, `fp_fetoxm1`, `fp_fetox`, `fp_ftwotox`, `fp_ftentox`, `fp_flogn`, `fp_flognp1`, `fp_flog10`, `fp_flog2`, `fp_fgetexp`, and `fp_fgetman`. The header includes `fp_emu.h` so the common `struct fp_ext` and state macros are in scope.

## Control Flow
The header itself has no executable flow. It primarily enables `fp_scan.S` and other C code to call into the log/exp family using consistent signatures.

## Dependencies
Dependencies are `fp_emu.h` and the matching function definitions in `fp_log.c`.

## Integration Points
`fp_scan.S` is the main consumer, mapping decoded FPU opcodes to these routines. The header also documents the expectation that operands are in the emulator’s internal extended format.

## Risks
The header is simple, but because many of the corresponding implementations are stubs, the declaration surface is larger than the truly implemented feature set. Consumers can call these functions successfully even when the semantic body is incomplete.

## Test/Build Signals
Build signal: successful inclusion and linkage of the declared symbols. Runtime validation depends on the implementations behind those declarations, especially distinguishing working functions like `fp_fsqrt` from placeholder ones.
