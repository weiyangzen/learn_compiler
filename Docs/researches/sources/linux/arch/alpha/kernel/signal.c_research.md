# Research: sources/linux/arch/alpha/kernel/signal.c

## Purpose
This file implements Alpha-specific signal delivery, signal-frame construction/restoration, OSF/1 compatibility signal syscalls, and the user-return work loop that decides between rescheduling, signal handling, and other user-mode callbacks.

## Important APIs/Data Structures
The key frame types are `struct sigframe` and `struct rt_sigframe`, which embed Alpha `sigcontext` or `ucontext` state for user-mode handlers. Core helpers are `restore_sigcontext()`, `setup_sigcontext()`, `setup_frame()`, `setup_rt_frame()`, `do_sigreturn()`, `do_rt_sigreturn()`, `do_signal()`, and `do_work_pending()`.

Compatibility entry points include `osf_sigprocmask`, `osf_sigaction`, and Alpha’s `rt_sigaction`. The file also coordinates with ptrace through `ptrace_set_bpt()` and `ptrace_cancel_bpt()` to preserve single-step behavior across signal delivery.

## Control Flow
When returning to userspace with pending work, Alpha entry code calls `do_work_pending()`. That loop first handles rescheduling, then enables interrupts and decides whether signals or resume-user-mode work are pending. If a signal is pending, it saves FPU state and calls `do_signal()`.

`do_signal()` temporarily removes any ptrace-installed breakpoint, asks generic signal code for the next deliverable signal, applies syscall-restart semantics when the interrupted context was a syscall, and then calls `handle_signal()`. `handle_signal()` chooses either `setup_frame()` or `setup_rt_frame()` depending on `SA_SIGINFO`, constructing the exact user stack frame and modifying registers to enter the handler.

Signal-return syscalls run through `do_sigreturn()` or `do_rt_sigreturn()`, which validate the user frame, restore general and FP state with `restore_sigcontext()`, reinstate the signal mask, and resume execution.

## Dependencies
The file depends on generic signal core APIs, Alpha `sigcontext`/`ucontext` layouts, ptrace breakpoint helpers, user-copy primitives, FPU save logic, and the syscall restart conventions encoded in Alpha registers `r0`, `r19`, and `pc`.

## Integration Points
It is tightly coupled to Alpha exception return code, syscall entry/exit conventions, and ptrace single-step support from `ptrace.c`. Userspace ABI compatibility depends on the exact frame layouts defined here.

## Risks
Signal-frame ABI bugs are severe because they break all user signal handlers and are difficult to diagnose. The file also mixes modern Linux signal behavior with OSF/1 compatibility syscalls. Interaction with syscall restart and ptrace breakpoint restoration is particularly subtle.

## Test/Build Signals
Good signals include successful delivery of standard and `SA_SIGINFO` handlers, working `sigreturn`/`rt_sigreturn`, correct restart of interrupted syscalls, passing ptrace single-step tests across signal delivery, and correct behavior of Alpha/OSF compatibility signal syscalls.
