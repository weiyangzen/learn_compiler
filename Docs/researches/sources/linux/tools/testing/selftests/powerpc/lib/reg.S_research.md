# Research: sources/linux/tools/testing/selftests/powerpc/lib/reg.S

## Purpose
Implements generic register save/restore routines for PowerPC selftests, giving C tests an assembly bridge for observing and restoring GPR and special register state.

## Important APIs/Data Structures
Defines exported assembly entry points such as `load_gpr`, `store_gpr`, and related register helpers declared through `reg.h`. The routines operate on memory buffers that mirror register ordering.

## Control Flow
Callers pass a pointer to a register buffer; load routines move buffer values into hardware registers, while store routines snapshot hardware registers back to memory. The functions return to the harness after preserving ABI-critical state.

## Dependencies
Includes `<ppc-asm.h>` and `reg.h`. It depends on PowerPC ABI register conventions and assembler macros for function entry/exit.

## Integration Points
Used by tests that detect GPR corruption across faults, branch-to-invalid-address paths, EBB handlers, or other low-level kernel transitions.

## Risks
Incorrect buffer sizing or ABI assumptions can corrupt stack, TOC, LR, or callee state. The routines are architecture-specific and not portable outside the expected PowerPC selftest build.

## Test/Build Signals
Build signal is successful assembly into the shared PowerPC selftest support library. Runtime signal is register-corruption tests reporting exact mismatches rather than crashing in the save/restore path.
