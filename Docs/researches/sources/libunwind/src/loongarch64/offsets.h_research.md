# Research: sources/libunwind/src/loongarch64/offsets.h

## Purpose
- This file exists to pin down OS `ucontext_t` and signal-frame offsets used by assembly helpers and signal unwinding.
- It primarily defines declarations, macros, or inline helpers that shape how neighboring translation units compile and interpret machine state.

## Important APIs/Data Structures
- Notable macros/constants: `LINUX_UC_FLAGS_OFF`, `LINUX_UC_LINK_OFF`, `LINUX_UC_STACK_OFF`, `LINUX_UC_SIGMASK_OFF`, `LINUX_UC_MCONTEXT_OFF`, `LINUX_UC_MCONTEXT_PC`.

## Control Flow
- The file has no standalone runtime function bodies; its effect is mainly through declarations, macros, and compile-time layout constants.

## Dependencies
- Dependencies are primarily structural: neighboring backend code relies on the declarations or constants defined here.

## Integration Points
- Integration is mostly structural: the file supplies helper declarations or constants that other backend translation units depend on.

## Risks
- Correctness depends on hard-coded ABI and OS layout assumptions; kernel or libc layout drift would break unwinding or context restore.

## Test/Build Signals
- Build signal: inclusion from the target backend must succeed without conflicting declarations or stale layout macros.

