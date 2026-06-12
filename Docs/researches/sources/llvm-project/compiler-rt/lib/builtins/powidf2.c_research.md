# Research: sources/llvm-project/compiler-rt/lib/builtins/powidf2.c

## Purpose
Implements integer-exponent power builtin `__powidf2` by exponentiation by squaring.

## Important APIs/Data Structures
- functions: `__powidf2`.

## Control Flow
The function initializes an accumulator, handles negative exponents by inverting the base, and repeatedly squares the base and multiplies selected powers while shifting the exponent.

## Dependencies
- includes `int_lib.h`.
- uses compiler-rt ABI visibility via `COMPILER_RT_ABI`.

## Integration Points
Integrated through compiler-rt builtins as an implementation of compiler-emitted helper symbols; callers are generated code, libgcc ABI compatibility layers, platform runtimes, or target startup code.

## Risks
- main risk is losing compatibility with compiler-emitted ABI expectations for this runtime component.

## Test/Build Signals
- source file size observed: 29 lines.
- validated by compiler-rt builtin tests and successful linkage of compiler-emitted helper calls for this symbol.
