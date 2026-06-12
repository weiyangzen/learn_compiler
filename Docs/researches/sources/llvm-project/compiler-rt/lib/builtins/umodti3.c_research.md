# Research: sources/llvm-project/compiler-rt/lib/builtins/umodti3.c

## Purpose
Implements unsigned remainder builtin `__umodti3`.

## Important APIs/Data Structures
- functions: `__umodti3`.

## Control Flow
The wrapper delegates to the matching combined divide/remainder helper and returns the quotient or remainder required by the builtin contract.

## Dependencies
- includes `int_lib.h`.
- conditional compilation: `CRT_HAS_128BIT`.
- uses compiler-rt ABI visibility via `COMPILER_RT_ABI`.
- requires `CRT_HAS_128BIT` for 128-bit integer paths.

## Integration Points
Integrated through compiler-rt builtins as an implementation of compiler-emitted helper symbols; callers are generated code, libgcc ABI compatibility layers, platform runtimes, or target startup code.

## Risks
- integer width assumptions, signed overflow, shift counts, and 128-bit availability are the main correctness hazards.

## Test/Build Signals
- source file size observed: 25 lines.
- validated by compiler-rt builtin tests and successful linkage of compiler-emitted helper calls for this symbol.
