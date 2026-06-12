# Research: sources/llvm-project/compiler-rt/lib/builtins/powitf2.c

## Purpose
Implements integer-exponent power builtin `__powitf2` by exponentiation by squaring.

## Important APIs/Data Structures
- functions: `__powitf2`.
- macros: `QUAD_PRECISION`.

## Control Flow
The function initializes an accumulator, handles negative exponents by inverting the base, and repeatedly squares the base and multiplies selected powers while shifting the exponent.

## Dependencies
- includes `fp_lib.h`.
- conditional compilation: `defined(CRT_HAS_TF_MODE)`.
- uses compiler-rt ABI visibility via `COMPILER_RT_ABI`.

## Integration Points
Integrated through compiler-rt builtins as an implementation of compiler-emitted helper symbols; callers are generated code, libgcc ABI compatibility layers, platform runtimes, or target startup code.

## Risks
- floating-point edge cases around NaN, signed zero, infinities, rounding modes, and target `long double` layout can cause subtle ABI mismatches.

## Test/Build Signals
- source file size observed: 34 lines.
- validated by compiler-rt builtin tests and successful linkage of compiler-emitted helper calls for this symbol.
