# Research: sources/linux/arch/arm/kernel/signal.c

## Purpose
This file implements ARM signal delivery and signal return, including signal frame layout, optional VFP/iWMMXt context preservation, sigpage generation, syscall-restart handling, and pending-work return-to-userspace processing.

## Important APIs/data structures
- Return syscalls: `sys_sigreturn()`, `sys_rt_sigreturn()`.
- Frame helpers: `restore_sigframe()`, `setup_sigframe()`, `get_sigframe()`, `setup_return()`, `setup_frame()`, `setup_rt_frame()`.
- Delivery engine: `handle_signal()`, `do_signal()`, `do_work_pending()`.
- Sigpage support: `get_signal_page()`, `signal_return_offset`, external `sigreturn_codes[]`.
- Optional FP helpers: `preserve_iwmmxt_context()`, `restore_iwmmxt_context()`, `preserve_vfp_context()`, `restore_vfp_context()`.

## Control flow
On signal return, the syscalls validate SP alignment, verify user access, restore blocked signals and register state from the user frame, optionally restore extended FP contexts, and return `regs->ARM_r0`. Invalid frames force `SIGSEGV`.

On delivery, `do_signal()` first handles syscall restart bookkeeping by rewinding PC and restoring original `r0` as needed. If a signal is pending, `handle_signal()` performs rseq adjustments, builds either a classic or realtime signal frame, synthesizes the return trampoline and handler PC/LR/CPSR state, validates resulting registers, and finishes through `signal_setup_done()`. If no signal is delivered, it restores the saved mask and may request in-kernel syscall restart.

`do_work_pending()` is the outer resume-to-userspace loop that interleaves rescheduling, signal delivery, uprobes, and generic user-mode work.

## Dependencies
- Generic signal, syscall restart, uprobe, rseq, and resume-user-mode helpers.
- ARM exception, cacheflush, VFP, and ABI definitions.
- Local frame definitions from `"signal.h"` and trampoline bytes from `sigreturn_codes.S`.

## Integration points
- Called from ARM exception/return-to-user assembly paths.
- Cooperates with process mm context (`mm->context.sigpage`) and `process.c` additional-page mapping.
- Depends on the sigpage/trampoline ABI staying synchronized with `sigreturn_codes.S`.

## Risks
- Signal frame layout and trampoline placement are strict userspace ABI.
- Incorrect CPSR/Thumb/FDPIC handling can break signal handlers or restarts.
- Extended FP context restore paths are security-sensitive because they consume user memory into privileged register state.

## Test/build signals
- Config sensitivity includes `CONFIG_IWMMXT`, `CONFIG_VFP`, `CONFIG_MMU`, `CONFIG_CPU_ENDIAN_BE8`, `CONFIG_ARM_THUMB`, and `CONFIG_DEBUG_RSEQ`.
- Strong runtime signals are successful signal handler execution/return, correct realtime signal arguments, working syscall restart semantics, and functioning sigpage trampolines.
