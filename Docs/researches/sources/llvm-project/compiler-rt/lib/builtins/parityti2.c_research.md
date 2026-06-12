# Research: sources/llvm-project/compiler-rt/lib/builtins/parityti2.c

## Purpose
Implements parity builtin `__parityti2`, returning the low-bit parity of the input population count.

## Important APIs/Data Structures
- functions: `__parityti2`.

## Control Flow
The function reduces the input using fixed masks, shifts, and additions or xors, then returns the count or parity bit.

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
- source file size observed: 31 lines.
- validated by compiler-rt builtin tests and successful linkage of compiler-emitted helper calls for this symbol.
