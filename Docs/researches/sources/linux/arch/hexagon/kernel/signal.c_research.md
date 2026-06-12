# Research: sources/linux/arch/hexagon/kernel/signal.c

## Purpose
This file implements Hexagon signal delivery and return. It builds user-space realtime signal frames, saves interrupted register state into `sigcontext`, restores that state on `rt_sigreturn`, and coordinates syscall restart semantics around signal handling.

## Important APIs/Data Structures
The core data structure is `struct rt_sigframe`, which holds `siginfo`, `ucontext`, and the trampoline return path. Key routines are `get_sigframe()`, `setup_sigcontext()`, `restore_sigcontext()`, `setup_rt_frame()`, `handle_signal()`, and `do_signal()`, all of which manipulate `struct pt_regs` and `struct sigcontext`.

## Control Flow
When returning to user mode, `do_signal()` checks for pending signals, decides whether a syscall needs restart adjustment, and if necessary calls `handle_signal()` to build a new frame. Signal delivery computes a user stack frame, verifies it with `access_ok()`, copies register state into user memory, arranges trampoline arguments, and redirects `regs->hvmer.vmel` to the handler; the reverse path restores registers and signal mask from the frame.

## Dependencies
The file depends on generic signal, syscall, task-stack, and uaccess helpers plus Hexagon-specific register, thread-info, cacheflush, signal, ucontext, and VDSO definitions. It also uses the syscall numbering conventions from `include/uapi/asm/unistd.h`.

## Integration Points
It integrates tightly with `include/uapi/asm/sigcontext.h`, `include/uapi/asm/user.h`, `kernel/trampoline.S`, `kernel/vdso.c`, and the user-return work path in `kernel/process.c`. Trap and syscall entry code feed it the saved `pt_regs` context it serializes to user space.

## Risks
Signal code is ABI-critical and security-sensitive because it copies privileged CPU state to and from user memory. Mistakes in frame layout, restart handling, or access validation can cause crashes, privilege problems, or hard-to-debug user-space corruption.

## Test/Build Signals
Compile coverage is unconditional. Runtime validation requires successful handler delivery, nested signal behavior, correct `rt_sigreturn`, and correct syscall restart cases such as `-ERESTARTSYS` and `-ERESTART_RESTARTBLOCK`.
