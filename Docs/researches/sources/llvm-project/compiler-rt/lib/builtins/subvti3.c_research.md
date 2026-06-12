# Research: sources/llvm-project/compiler-rt/lib/builtins/subvti3.c

## Purpose
Implements checked signed integer subtraction builtin `__subvti3` that reports overflow.

## Important APIs/Data Structures
- functions: `__subvti3`.

## Control Flow
The function computes the candidate result with overflow detection or explicit boundary checks, returns it on success, and calls the compiler-rt overflow handler on failure.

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
- source file size observed: 33 lines.
- validated by compiler-rt builtin tests and successful linkage of compiler-emitted helper calls for this symbol.
