# Research: sources/linux/arch/sh/kernel/cpu/sh2a/entry.S

## Purpose
Implements SH-2A low-level exception and system-call entry plumbing. It saves machine state, separates user and kernel return paths, and bridges hardware trap formats into the higher-level SH trap handlers.

## Important APIs/Data Structures
- Assembly entry `ENTRY(exception_handler)`.
- Assembly entry `ENTRY(sh_bios_handler)`.
- Assembly entry `ENTRY(address_error_trap_handler)`.
- Assembly entry `ENTRY(exception_handling_table)`.
- Local control label `interrupt_entry`.
- Local control label `trap_entry`.
- Local control label `restore_all`.
- Local control label `__cpu_mode`.

## Control Flow
Execution starts at the top-level exception entry, snapshots register state onto the active or freshly switched kernel stack, derives the trap context, and then branches into syscall, interrupt, fault, or return-to-user slow paths. The code also contains explicit logic for privilege transitions and, on SMP builds, CPU-local state selection.

## Dependencies
- Includes <linux/linkage.h>
- Includes <asm/asm-offsets.h>
- Includes <asm/thread_info.h>
- Includes <cpu/mmu_context.h>
- Includes <asm/unistd.h>
- Includes <asm/errno.h>
- Includes <asm/page.h>
- Includes <asm/entry-macros.S>

## Integration Points
- Exports the primary trap or exception entry symbols consumed by vector setup code.
- Uses C helpers declared in the included asm headers after the raw register save is complete.

## Risks
Assembly entry code is highly fragile: stack offsets, privilege-bit handling, and save/restore ordering must match the exact ABI and `pt_regs` expectations. Any mismatch corrupts debugging, signal delivery, or kernel re-entry.

## Test/Build Signals
- Build signal is successful assembly with generated offset headers in sync.
- Runtime signal is correct handling of syscalls, traps, and returns to user mode on the targeted SH core.
