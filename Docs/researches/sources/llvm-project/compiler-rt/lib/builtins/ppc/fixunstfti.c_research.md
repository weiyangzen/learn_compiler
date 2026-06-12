# Research: sources/llvm-project/compiler-rt/lib/builtins/ppc/fixunstfti.c

## Purpose
Implements PowerPC long-double or quad helper `fixunstfti` used to match GCC-compatible runtime ABI behavior.

## Important APIs/Data Structures
- functions: `__fixunstfti`.
- macros: `BIAS`.

## Control Flow
Control flow is mostly straight-line helper logic, with preprocessor conditionals selecting target ABI, format, or availability paths.

## Dependencies
- includes `../int_math.h`.

## Integration Points
Integrated through compiler-rt builtins as an implementation of compiler-emitted helper symbols; callers are generated code, libgcc ABI compatibility layers, platform runtimes, or target startup code.

## Risks
- floating-point edge cases around NaN, signed zero, infinities, rounding modes, and target `long double` layout can cause subtle ABI mismatches.

## Test/Build Signals
- source file size observed: 115 lines.
- validated by compiler-rt builtin tests and successful linkage of compiler-emitted helper calls for this symbol.
