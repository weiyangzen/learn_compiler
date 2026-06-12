# Research: sources/llvm-project/compiler-rt/lib/builtins/multi3.c

## Purpose
Implements compiler-rt multiplication builtin `__multi3` for the named scalar width or format.

## Important APIs/Data Structures
- functions: `__mulddi3`, `__multi3`.

## Control Flow
Control flow is mostly straight-line helper logic, with preprocessor conditionals selecting target ABI, format, or availability paths.

## Dependencies
- includes `int_lib.h`.
- conditional compilation: `CRT_HAS_128BIT`.
- uses compiler-rt ABI visibility via `COMPILER_RT_ABI`.
- requires `CRT_HAS_128BIT` for 128-bit integer paths.

## Integration Points
Integrated through compiler-rt builtins as an implementation of compiler-emitted helper symbols; callers are generated code, libgcc ABI compatibility layers, platform runtimes, or target startup code.

## Risks
- floating-point edge cases around NaN, signed zero, infinities, rounding modes, and target `long double` layout can cause subtle ABI mismatches.
- integer width assumptions, signed overflow, shift counts, and 128-bit availability are the main correctness hazards.

## Test/Build Signals
- source file size observed: 51 lines.
- validated by compiler-rt builtin tests and successful linkage of compiler-emitted helper calls for this symbol.
