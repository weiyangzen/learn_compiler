# Research: sources/linux/arch/m68k/math-emu/fp_trig.h

## Purpose
This header declares the trigonometric, inverse-trigonometric, hyperbolic, and `fsincos` helper entry points for the floating-point emulator.

## Important APIs/Data Structures
The declared APIs are `fp_fsin`, `fp_fcos`, `fp_ftan`, `fp_fasin`, `fp_facos`, `fp_fatan`, `fp_fsinh`, `fp_fcosh`, `fp_ftanh`, `fp_fatanh`, and `fp_fsincos0` through `fp_fsincos7`. The header includes `fp_emu.h` so `struct fp_ext` and state macros are available.

## Control Flow
There is no executable flow in the header. Its role is to define the callable surface that `fp_scan.S` can dispatch to after decoding transcendental opcodes.

## Dependencies
Dependencies are `fp_emu.h` and matching implementations in `fp_trig.c`.

## Integration Points
The main integration point is the opcode dispatch table in `fp_scan.S`, which names these symbols directly. The header also documents that the inputs and outputs use the emulator’s internal extended format.

## Risks
Like `fp_log.h`, this header exposes a fuller API surface than the current implementation quality behind it. Callers can link against all symbols even though most bodies are placeholders.

## Test/Build Signals
Build signal: successful inclusion and linkage of all declared trig symbols. Runtime behavior depends entirely on the implementation quality in `fp_trig.c`.
