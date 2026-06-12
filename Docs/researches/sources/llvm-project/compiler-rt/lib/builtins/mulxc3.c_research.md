# Research: sources/llvm-project/compiler-rt/lib/builtins/mulxc3.c

## Purpose
Implements compiler-rt complex multiplication builtin `__mulxc3` with IEEE NaN/infinity recovery behavior.

## Important APIs/Data Structures
- functions: `__mulxc3`.

## Control Flow
The function computes direct real and imaginary products, detects all-NaN results, canonicalizes infinities or NaNs if required, and recomputes with signed infinity scaling.

## Dependencies
- includes `int_lib.h`, `int_math.h`.
- conditional compilation: `!_ARCH_PPC`.
- uses compiler-rt ABI visibility via `COMPILER_RT_ABI`.

## Integration Points
Integrated through compiler-rt builtins as an implementation of compiler-emitted helper symbols; callers are generated code, libgcc ABI compatibility layers, platform runtimes, or target startup code.

## Risks
- floating-point edge cases around NaN, signed zero, infinities, rounding modes, and target `long double` layout can cause subtle ABI mismatches.

## Test/Build Signals
- source file size observed: 69 lines.
- validated by compiler-rt builtin tests and successful linkage of compiler-emitted helper calls for this symbol.
