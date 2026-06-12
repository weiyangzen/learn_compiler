# Research: sources/linux/arch/arc/kernel/signal.c

## Purpose
Implements ARC signal frame creation, `rt_sigreturn`, register save/restore, and restart behavior for return-to-user paths.

## Important APIs/Data Structures
- The file is mostly build or ABI metadata rather than a function-heavy implementation unit.

## Control Flow
Signal delivery builds an `rt_sigframe`, copies scratch and ARCv2 extension registers to user memory, sets handler arguments and restorer state, and clears delay-slot state before entering the handler. `rt_sigreturn` validates alignment and accessibility, restores signal masks and registers, forces user mode, and blocks syscall restart when appropriate.

## Dependencies
- Includes: <linux/signal.h>, <linux/ptrace.h>, <linux/personality.h>, <linux/uaccess.h>, <linux/syscalls.h>, <linux/resume_user_mode.h>, <linux/sched/task_stack.h>, <asm/ucontext.h>

## Integration Points
Called from the shared ARC return-to-user assembly path via `do_signal()` and consumes the UAPI `sigcontext`/`ucontext` layouts.

## Risks
This code mixes user-copy fault handling with architecture-specific register semantics. Delay-slot, altstack, and restorer handling are all correctness-critical for user-visible behavior.

## Test/Build Signals
Exercised by any delivered signal, signal-return path, and restartable syscall behavior on ARC.
