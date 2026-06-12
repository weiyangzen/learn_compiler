# Research: sources/linux/arch/x86/entry/entry_32.S

## Purpose
This is the core 32-bit x86 syscall, interrupt, exception, and return-path assembly file. It establishes stack frames, switches CR3 and stacks when needed, dispatches system calls, and restores userspace state safely under PTI, ESPFIX, and mitigation constraints.

## Important APIs and Data Structures
- Major entry points:
  - `entry_SYSENTER_32`
  - `entry_INT80_32`
- Key macros defined here:
  - `SWITCH_TO_USER_CR3`
  - `SWITCH_TO_KERNEL_CR3`
  - `BUG_IF_WRONG_CR3`
  - `FIXUP_FRAME`
  - `IRET_FRAME`
  - `SAVE_ALL`
  - `SAVE_ALL_NMI`
  - `RESTORE_REGS`
  - `RESTORE_ALL_NMI`
  - `SWITCH_TO_ENTRY_STACK`
  - `PARANOID_EXIT_TO_KERNEL_MODE`
- Frame-state markers: `CS_FROM_ENTRY_STACK`, `CS_FROM_USER_CR3`, `CS_FROM_KERNEL`, `CS_FROM_ESPFIX`.
- Includes `asm/idtentry.h` to instantiate many IDT stubs through macros.

## Control Flow
- Early macros normalize entry frames, reconstruct missing `pt_regs` state for kernel-mode entries, and manage PTI CR3 switching.
- `entry_SYSENTER_32` starts on the entry stack, switches to kernel CR3, builds a synthetic `pt_regs`, sanitizes flags, calls `do_SYSENTER_32`, and on the fast return path restores registers and exits with `sysexit`.
- `entry_INT80_32` saves the full register state, calls `do_int80_syscall_32`, then returns through common restore/IRET logic.
- Return paths switch back to the entry stack, apply ESPFIX where needed, switch to user CR3, restore user registers, clear buffers, and execute `iret`.
- The file also defines NMI-safe save/restore logic, espfix unwind helpers, and macro-generated interrupt/exception entry stubs.

## Dependencies
- Numerous architecture headers for thread info, per-CPU state, SMAP, alternatives, traps, and branch speculation controls.
- Shared macros from `calling.h`.
- C entry handlers such as `do_SYSENTER_32`, `do_int80_syscall_32`, and generic exception handlers.

## Integration Points
- This file is one of the core products of `arch/x86/entry/Makefile`.
- It sits directly on the boundary between CPU hardware entry behavior and higher-level kernel C handlers.
- Its macros and symbols interact with PTI, vm86, ESPFIX, vDSO syscall stubs, and IDT entry generation.

## Risks
- It is extremely stateful: stack layout, CR3 state, flags, and segment assumptions all interact.
- Fast paths like SYSENTER are difficult to modify safely because hardware saves less state than INT-based entry.
- Bugs often manifest as catastrophic failures: bad returns to userspace, corrupted registers, or faults during exception handling.

## Test/Build Signals
- Build-time signals include successful assembly, relocation handling, and objtool/unwind validation where applicable.
- Runtime validation must include SYSENTER and INT80 syscall paths, PTI on/off, ESPFIX scenarios, NMI nesting, and iret fault recovery.
- Comments in the file indicate several historical edge cases, so regression testing should include unusual user flag and vm86 states.
