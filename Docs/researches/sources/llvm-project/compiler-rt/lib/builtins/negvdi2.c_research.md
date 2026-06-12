# Research: sources/llvm-project/compiler-rt/lib/builtins/negvdi2.c

## Purpose
Implements checked signed integer negation builtin `__negvdi2` that reports overflow for the minimum value.

## Important APIs/Data Structures
- functions: `__negvdi2`.

## Control Flow
The function computes the candidate result with overflow detection or explicit boundary checks, returns it on success, and calls the compiler-rt overflow handler on failure.

## Dependencies
- includes `int_lib.h`.
- uses compiler-rt ABI visibility via `COMPILER_RT_ABI`.

## Integration Points
Integrated through compiler-rt builtins as an implementation of compiler-emitted helper symbols; callers are generated code, libgcc ABI compatibility layers, platform runtimes, or target startup code.

## Risks
- integer width assumptions, signed overflow, shift counts, and 128-bit availability are the main correctness hazards.

## Test/Build Signals
- source file size observed: 25 lines.
- validated by compiler-rt builtin tests and successful linkage of compiler-emitted helper calls for this symbol.
