# Research: sources/linux/arch/parisc/math-emu/math-emu.h

## Purpose
Provides the minimal public interface between PARISC trap handling and the floating-point emulation subsystem.

## Important APIs/Data Structures
Primary declaration: `int handle_fpe(struct pt_regs *regs);`
Primary dependency type: `struct pt_regs` from `<asm/ptrace.h>`.

## Control Flow
This header does not implement logic. It exposes the trap-entry function that higher-level exception handling can call when a floating-point assist or fault must be serviced in software.

## Dependencies
Direct include: `<asm/ptrace.h>`.
It depends on the architecture trap frame definition matching the implementation of `handle_fpe()` elsewhere in the math-emulation subsystem.

## Integration Points
Any PARISC trap code that wants to hand control to the software FPU includes this header. It is effectively the narrow API boundary between generic trap handling and the opcode-specific machinery in `fpudispatch.c` plus the arithmetic helpers.

## Risks
The file is tiny, but the declaration is ABI-significant. A mismatch between this prototype and the implementation or trap-frame layout would break exception handling at runtime.

## Test/Build Signals
Build signal: callers can include the header without incomplete-type or prototype mismatches.
Behavioral signals: successful entry into software FPU handling from real FP assist faults.
