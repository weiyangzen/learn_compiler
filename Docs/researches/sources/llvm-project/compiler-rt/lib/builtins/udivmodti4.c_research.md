# Research: sources/llvm-project/compiler-rt/lib/builtins/udivmodti4.c

## Purpose
Implements combined unsigned divide/remainder builtin `__udivmodti4`.

## Important APIs/Data Structures
- functions: `udiv128by64to64default`, `udiv128by64to64`, `__udivmodti4`.

## Control Flow
The function handles narrow and power-of-two cases first, normalizes numerator and denominator into quotient and remainder words, then runs a shift/subtract division loop and optionally stores the remainder.

## Dependencies
- includes `int_lib.h`.
- conditional compilation: `CRT_HAS_128BIT`, `defined(__x86_64__) && !defined(__arm64ec__)`.
- uses compiler-rt ABI visibility via `COMPILER_RT_ABI`.
- requires `CRT_HAS_128BIT` for 128-bit integer paths.

## Integration Points
Integrated through compiler-rt builtins as an implementation of compiler-emitted helper symbols; callers are generated code, libgcc ABI compatibility layers, platform runtimes, or target startup code.

## Risks
- integer width assumptions, signed overflow, shift counts, and 128-bit availability are the main correctness hazards.

## Test/Build Signals
- source file size observed: 158 lines.
- validated by compiler-rt builtin tests and successful linkage of compiler-emitted helper calls for this symbol.
