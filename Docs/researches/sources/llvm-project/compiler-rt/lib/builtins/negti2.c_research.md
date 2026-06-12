# Research: sources/llvm-project/compiler-rt/lib/builtins/negti2.c

## Purpose
Implements compiler-rt negation builtin `__negti2` for the named scalar type.

## Important APIs/Data Structures
- functions: `__negti2`.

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
- main risk is losing compatibility with compiler-emitted ABI expectations for this runtime component.

## Test/Build Signals
- source file size observed: 25 lines.
- validated by compiler-rt builtin tests and successful linkage of compiler-emitted helper calls for this symbol.
