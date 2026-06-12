# Research: sources/llvm-project/compiler-rt/lib/builtins/ucmpdi2.c

## Purpose
Implements unsigned comparison builtin `__ucmpdi2` for multiword integer values.

## Important APIs/Data Structures
- functions: `__ucmpdi2`, `__aeabi_ulcmp`.

## Control Flow
Control flow is mostly straight-line helper logic, with preprocessor conditionals selecting target ABI, format, or availability paths.

## Dependencies
- includes `int_lib.h`.
- conditional compilation: `__ARM_EABI__`.
- uses compiler-rt ABI visibility via `COMPILER_RT_ABI`.

## Integration Points
Integrated through compiler-rt builtins as an implementation of compiler-emitted helper symbols; callers are generated code, libgcc ABI compatibility layers, platform runtimes, or target startup code.

## Risks
- integer width assumptions, signed overflow, shift counts, and 128-bit availability are the main correctness hazards.

## Test/Build Signals
- source file size observed: 42 lines.
- validated by compiler-rt builtin tests and successful linkage of compiler-emitted helper calls for this symbol.
