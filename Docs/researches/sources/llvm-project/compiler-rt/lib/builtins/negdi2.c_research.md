# Research: sources/llvm-project/compiler-rt/lib/builtins/negdi2.c

## Purpose
Implements compiler-rt negation builtin `__negdi2` for the named scalar type.

## Important APIs/Data Structures
- functions: `__negdi2`.

## Control Flow
Control flow is mostly straight-line helper logic, with preprocessor conditionals selecting target ABI, format, or availability paths.

## Dependencies
- includes `int_lib.h`.
- uses compiler-rt ABI visibility via `COMPILER_RT_ABI`.

## Integration Points
Integrated through compiler-rt builtins as an implementation of compiler-emitted helper symbols; callers are generated code, libgcc ABI compatibility layers, platform runtimes, or target startup code.

## Risks
- main risk is losing compatibility with compiler-emitted ABI expectations for this runtime component.

## Test/Build Signals
- source file size observed: 21 lines.
- validated by compiler-rt builtin tests and successful linkage of compiler-emitted helper calls for this symbol.
