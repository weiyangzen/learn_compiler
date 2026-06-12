# Research: sources/linux/arch/x86/kernel/process_32.c

## Purpose
This file implements the 32-bit-specific pieces of x86 process handling: register dumping, release/startup of 32-bit thread state, and the actual 32-bit `__switch_to()` routine.

## Important APIs/Data Structures
Major entry points are `__show_regs()`, `release_thread()`, `start_thread()`, and `__switch_to()`. It works with `struct thread_struct`, `struct pt_regs`, TLS descriptors, vm86 state, and per-CPU scheduler pointers.

## Control Flow
`__show_regs()` prints the saved trap frame and, in full mode, CR and debug register state. `start_thread()` installs clean user-mode segment selectors and an interrupt-enabled EFLAGS value for a fresh task image. `__switch_to()` saves FPU state, saves GS, loads TLS for the next task, calls `switch_to_extra()`, ends any paravirt lazy context, refreshes the task stack/SYSENTER setup, restores GS if needed, updates `current_task`, and programs resctrl state.

## Dependencies
It depends on FPU scheduling code, vm86 cleanup, TLS/GDT helpers, sysenter refresh, resctrl, and the shared `process.h` gate for extra context-switch work.

## Integration Points
The generic fork/teardown path in `process.c` prepares the thread state that this file consumes. Trap/bug reporting paths use `__show_regs()`, and scheduler context switches enter here on 32-bit kernels.

## Risks
Segment handling is delicate on 32-bit x86. The comments explicitly call out ordering constraints around GS/TLS and the need to avoid lazy FPU assumptions from older hardware-switching designs.

## Test/Build Signals
This code is exercised by every 32-bit context switch, exec, and register dump. Successful vm86 cleanup, SYSENTER behavior, and ptrace-visible startup state are practical signals that it remains correct.
