# Research: sources/linux/arch/sparc/include/asm/winmacro.h

## Purpose
Defines SPARC assembly macros for saving/loading register windows, trap frames, and current-task pointers on 32-bit SPARC.

## Important APIs/Data Structures
- `STORE_WINDOW()` and `LOAD_WINDOW()` move local/input register windows to or from memory using `RW_*` offsets.
- `LOAD_PT_*` and `STORE_PT_*` families transfer pieces of `struct pt_regs` trap frames, culminating in `LOAD_PT_ALL()` and `STORE_PT_ALL()`.
- `SAVE_BOLIXED_USER_STACK()` preserves a problematic user register window into thread-info scratch storage.
- `LOAD_CURRENT()` resolves the current task pointer, with distinct SMP and UP implementations.

## Control Flow
These are pure assembly building blocks. Trap/exception code and low-level context-switch paths compose the smaller macros to reconstruct or spill register state in the correct architectural order, then derive the current task pointer via CPU-ID dependent lookup.

## Dependencies
Depends on `<asm/ptrace.h>` for trap-frame and register-window offsets. The SMP variant also relies on ASI and per-CPU layout expectations established elsewhere in the SPARC port.

## Integration Points
Consumed by handwritten assembly in trap handling, window overflow/underflow, signal return, and scheduler/entry code. The `.cpuid_patch` section inside `LOAD_CURRENT()` shows direct integration with runtime CPU-ID patching.

## Risks
High correctness sensitivity: offsets, alignment, and register ordering must match the live ABI exactly. Bugs here tend to manifest as catastrophic trap corruption or wrong-current-task resolution. The SMP `LOAD_CURRENT()` path is especially architecture-fragile because it contains per-implementation patches for SUN4D and LEON.

## Test/Build Signals
Build signal is successful assembly of SPARC entry code that includes these macros. There are no standalone tests; runtime exception handling is the effective validation path.
