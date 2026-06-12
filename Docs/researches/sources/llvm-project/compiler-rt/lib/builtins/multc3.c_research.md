# Research: sources/llvm-project/compiler-rt/lib/builtins/multc3.c

## Purpose
Implements compiler-rt complex multiplication builtin `__multc3` with IEEE NaN/infinity recovery behavior.

## Important APIs/Data Structures
- functions: `__multc3`.
- macros: `QUAD_PRECISION`.

## Control Flow
The function computes direct real and imaginary products, detects all-NaN results, canonicalizes infinities or NaNs if required, and recomputes with signed infinity scaling.

## Dependencies
- includes `fp_lib.h`, `int_lib.h`, `int_math.h`.
- conditional compilation: `defined(CRT_HAS_128BIT) && defined(CRT_HAS_F128)`.
- uses compiler-rt ABI visibility via `COMPILER_RT_ABI`.
- requires `CRT_HAS_128BIT` for 128-bit integer paths.

## Integration Points
Integrated through compiler-rt builtins as an implementation of compiler-emitted helper symbols; callers are generated code, libgcc ABI compatibility layers, platform runtimes, or target startup code.

## Risks
- floating-point edge cases around NaN, signed zero, infinities, rounding modes, and target `long double` layout can cause subtle ABI mismatches.

## Test/Build Signals
- source file size observed: 70 lines.
- validated by compiler-rt builtin tests and successful linkage of compiler-emitted helper calls for this symbol.
