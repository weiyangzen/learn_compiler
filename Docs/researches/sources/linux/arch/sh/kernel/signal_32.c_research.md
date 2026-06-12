# Research: sources/linux/arch/sh/kernel/signal_32.c

## Purpose
32-bit SH signal delivery and signal-return implementation.

## Important APIs/Data Structures
- Key functions: `restore_sigcontext_fpu()`, `save_sigcontext_fpu()`, `restore_sigcontext()`, `sys_sigreturn()`, `sys_rt_sigreturn()`, `setup_sigcontext()`, `get_sigframe()`, `setup_frame()`
- Syscall-facing entry points: `sys_sigreturn()`, `sys_rt_sigreturn()`, `do_notify_resume()`

## Control Flow
restore_sigcontext()/setup_sigcontext() move register state between pt_regs and user-visible sigcontext frames, with optional FPU save/restore. sys_sigreturn() and sys_rt_sigreturn() validate user frames, restore blocked signals and machine state, and return to user mode. setup_frame()/setup_rt_frame() construct the outgoing user stack frame, handle_syscall_restart() fixes restartable syscall semantics, and do_signal()/do_notify_resume() decide whether to deliver a signal or resume normal execution.

## Dependencies
- Included headers indicate dependencies on `linux/sched.h`, `linux/sched/task_stack.h`, `linux/mm.h`, `linux/smp.h`, `linux/kernel.h`, `linux/signal.h`, `linux/errno.h`, `linux/wait.h`, `linux/ptrace.h`, `linux/unistd.h`.

## Integration Points
Closely coupled to entry-common.S return-to-user paths, process_32.c register layout, ptrace single-step state, alternate signal stacks, and optional FPU handling.

## Risks
Signal frame layout is user ABI. Bugs corrupt user registers, break sigreturn, or mishandle restartable syscalls. Because the file also compensates for old unwinder limitations with UNWINDGUARD, stack layout changes can affect debugging as well as correctness.

## Test/Build Signals
- Build signals are successful assembly-visible syscall symbols and linkage to FPU helpers. Runtime signals are working classic and realtime signals, correct sigreturn behavior, valid alternate-stack use, and proper EINTR/restart semantics.
