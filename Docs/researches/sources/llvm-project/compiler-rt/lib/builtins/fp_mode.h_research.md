# Research: sources/llvm-project/compiler-rt/lib/builtins/fp_mode.h

## Purpose
Internal interface for compiler-rt helpers that need to query floating-point rounding mode or raise an inexact exception without depending directly on libc `fenv.h`.

## Important APIs/Data Structures
Defines enum `CRT_FE_ROUND_MODE` with `CRT_FE_TONEAREST`, `CRT_FE_DOWNWARD`, `CRT_FE_UPWARD`, and `CRT_FE_TOWARDZERO`. Declares `__fe_getround` and `__fe_raise_inexact`.

## Control Flow
There is no executable control flow in the header. It establishes the contract that generic or target-specific `.c` files implement.

## Dependencies
Self-contained except for the C compiler. Implementations include it from generic, i386, and LoongArch locations in this work item.

## Integration Points
Integrated by floating-point conversion/arithmetic code that needs target-neutral names for floating environment behavior.

## Risks
The enum must remain in sync with all implementations. Adding a mode or changing meaning requires target-specific updates.

## Test/Build Signals
Build signal is all `fp_mode.c` variants compiling against this declaration. Tests should verify each target maps hardware control-register encodings to these enum values.
