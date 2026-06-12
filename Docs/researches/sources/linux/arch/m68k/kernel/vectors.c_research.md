# Research: sources/linux/arch/m68k/kernel/vectors.c

## Purpose
This file owns the m68k exception vector table and initializes it for generic traps, interrupts, syscalls, and optional FPU support packages.

## Important APIs/data structures
Important symbols are the global `e_vector vectors[256]`, `base_trap_init()`, and `trap_init()`. Assembly entry points referenced here include `system_call`, `buserr`, `trap`, `nmihandler`, and optional `fpu_emu` plus 040/060 FPSP/IFPSP helpers.

## Control flow
`base_trap_init()` runs very early, optionally saving the Sun3x PROM VBR, moves the VBR to the local `vectors[]` array, installs the 060 unimplemented-integer vector if needed, and seeds bus error, illegal instruction, and syscall vectors. `trap_init()` then fills interrupt slots with `bad_inthandler`, defaults non-user exception slots to `trap`, sets user vectors to bad interrupts, wires optional FPU emulation/support-package vectors, and special-cases Amiga NMI to `rte`.

## Dependencies
It depends on CPU/FPU feature macros, `asm/traps.h`, and low-level assembler handlers defined elsewhere in the arch tree.

## Integration points
`ints.c` later mutates interrupt-related entries in this table during IRQ setup. `traps.c` provides the C-side handlers reached by the installed stubs. Early boot files call `base_trap_init()`.

## Risks
Incorrect vector initialization breaks core exception handling globally. Because the table is writable and later patched by IRQ setup, ordering matters: early defaults must be safe before per-machine handlers arrive.

## Test/build signals
Runtime validation is basic exception, syscall, and interrupt delivery working across CPU/FPU variants. Build coverage depends on FPU emulation/support-package configs and machine-specific conditions like Amiga and Sun3x.
