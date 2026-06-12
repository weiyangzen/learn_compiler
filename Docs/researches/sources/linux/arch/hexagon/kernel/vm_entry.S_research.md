# Research: sources/linux/arch/hexagon/kernel/vm_entry.S

## Purpose
This assembly file is the main Hexagon VM event and exception entry/exit path. It saves CPU state into `pt_regs`, dispatches interrupts, traps, and exceptions to C handlers, checks pending work before returning to user mode, and restores registers on exit.

## Important APIs/Data Structures
The file defines save/restore macros around the `struct pt_regs` layout and exports labels such as `_K_enter_genex`, `_K_enter_interrupt`, `_K_enter_trap0`, `_K_enter_machcheck`, `_K_enter_debug`, `event_dispatch`, `check_work_pending`, `restore_all`, and `ret_from_fork`. It relies heavily on generated offsets from `asm-offsets.h`.

## Control Flow
Each entry label saves the current register set, annotates the entry reason, and branches into the correct C handler such as trap, interrupt, or fault code. On the way out, `check_work_pending` routes into the process-layer user-return hook before `restore_all` rebuilds machine state and executes the return-to-exception instruction.

## Dependencies
It depends on `asm-offsets.h`, memory layout constants, thread-info definitions, and the Hexagon VM ABI. Correctness also depends on `struct pt_regs` staying synchronized with the offsets generated from `asm-offsets.c`.

## Integration Points
This is the assembly hub for `traps.c`, `vm_events.c`, and `process.c`, and it also participates in new-task startup through `ret_from_fork`. It is one of the core VM support objects required by the Hexagon kernel Makefile.

## Risks
This file sits on the architecture critical path: any save/restore mistake corrupts interrupts, syscalls, signals, or scheduling. Because it mixes multiple entry classes and pending-work checks, control-flow drift can create extremely subtle kernel-state bugs.

## Test/Build Signals
Assembly against generated offsets is the immediate build signal. Runtime coverage is broad: boot viability, interrupt delivery, syscall return, signal return, and successful fork all depend on this file working.
