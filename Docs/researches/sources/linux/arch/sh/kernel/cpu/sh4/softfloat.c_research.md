# Research: sources/linux/arch/sh/kernel/cpu/sh4/softfloat.c

## Purpose
This file implements the software floating-point helper routines used by SH-4 denormal and exceptional-operation emulation. It provides float32/float64 add/sub/mul/div, normalization, packing/unpacking, rounding, and wide-integer helper routines.

## Important APIs/data structures
- Primitive bit helpers such as `extractFloat*`, `packFloat*`, `shift*RightJamming`, `countLeadingZeros*`, `add128`, and `mul64To128`.
- Core arithmetic helpers: `float32_add/sub/mul/div`, `float64_add/sub/mul/div`, and `float64_to_float32`.
- Internal normalization and rounding helpers like `normalizeRoundAndPackFloat32/64` and `roundAndPackFloat32/64`.
- External hooks `float_raise()` and `float_rounding_mode()` supplied by `fpu.c`.

## Control flow
- The file first defines bit extraction, packing, and normalization utilities.
- Higher-level arithmetic routines decompose operands, handle NaN/Inf/zero/subnormal cases, perform aligned integer arithmetic, and repack the result with the active rounding mode.
- Exception conditions route through `float_raise()` so the FPU layer can accumulate status flags.
- `fpu.c` calls these helpers from its trap-time denormal emulation paths.

## Dependencies
- SH FPU emulation contract in `fpu.c`.
- FPSCR rounding-mode constants and exception-flag definitions from included headers.
- Precise integer-width assumptions baked into the typedefs and helper logic.

## Integration points
- This file is linked only when SH hardware FPU support is enabled, as a software assist rather than a full soft-float ABI replacement.
- `fpu.c` uses the exported arithmetic functions during trap handling.
- Numerical behavior for denormal/emulated cases depends entirely on this implementation.

## Risks
- Floating-point emulation code is notoriously subtle; silent numerical inaccuracies are a primary risk.
- The file is long and algorithmically dense, making review and modification expensive.
- It mixes public helpers with many tightly coupled static routines, so local changes can have wide numerical effects.

## Test/build signals
- Build signal is successful linkage against `fpu.c` with no missing helper symbols.
- Runtime validation requires targeted floating-point conformance tests, especially around denormals, NaNs, infinities, and rounding modes.
- Regressions are likely to surface as wrong arithmetic results rather than crashes.

