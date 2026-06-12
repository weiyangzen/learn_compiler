# Research: sources/linux/arch/riscv/kernel/compat_signal.c

## Purpose
Implements 32-bit compatibility signal frame setup and return handling on RISC-V kernels that support compat tasks. It converts between native `pt_regs` state and 32-bit user-visible signal/ucontext layouts.

## Important APIs/Data Structures
- `struct compat_sigcontext`, `struct compat_ucontext`, `struct compat_rt_sigframe`.
- `compat_restore_fp_state()` and `compat_save_fp_state()` move FPU state to and from user memory when `CONFIG_FPU` is enabled.
- `compat_restore_sigcontext()`, `compat_setup_sigcontext()`.
- `COMPAT_SYSCALL_DEFINE0(rt_sigreturn)` restores user execution from the compat frame.
- `compat_setup_rt_frame()` builds a frame for signal delivery.

## Control Flow
For delivery, `compat_setup_rt_frame()` chooses a signal stack location, copies `siginfo`, writes `ucontext` fields, saves altstack and register/FPU state, and then rewrites `regs->epc`, `sp`, and argument registers so execution enters the handler with `ra` pointing at the compat VDSO `rt_sigreturn`. On return, `compat_sys_rt_sigreturn()` validates frame accessibility, restores blocked signals, register state, FPU state, and altstack, then resumes with the restored `a0`. Bad frames are logged and forced to `SIGSEGV`.

## Dependencies
Uses generic compat, signal, uaccess, syscall, altstack, and current-task support plus RISC-V compat register conversion helpers and VDSO symbol lookup.

## Integration Points
Tied directly to `compat_syscall_table.c` through `compat_sys_rt_sigreturn` and to the compat VDSO image through `COMPAT_VDSO_SYMBOL(..., rt_sigreturn)`. It also cooperates with the architecture FPU save/restore path.

## Risks
- User ABI layout is fixed and padded for future growth; changing structure semantics carelessly would break compat userspace.
- The code currently rejects any nonzero reserved extension state, so future ISA state growth needs coordinated expansion.
- Stack placement bugs become user-visible crashes or signal-return corruption quickly.

## Test/Build Signals
- `CONFIG_FPU` toggles whether FP state is actually marshaled.
- The presence of the compat VDSO return trampoline is a critical integration/build signal.
- Runtime signals are successful signal delivery/return for 32-bit tasks and the bad-frame ratelimited log.
