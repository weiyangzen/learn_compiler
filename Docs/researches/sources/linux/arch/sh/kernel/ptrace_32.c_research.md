# Research: sources/linux/arch/sh/kernel/ptrace_32.c

## Purpose
Main 32-bit SH ptrace implementation, covering general/FPU/DSP regsets, single-step support, syscall tracing, and ptrace-visible hardware breakpoints.

## Important APIs/Data Structures
- Key functions: `get_stack_long()`, `put_stack_long()`, `ptrace_triggered()`, `set_single_step()`, `user_enable_single_step()`, `user_disable_single_step()`, `ptrace_disable()`, `genregs_get()`
- Syscall-facing entry points: `do_syscall_trace_enter()`, `do_syscall_trace_leave()`

## Control Flow
Single-step is implemented by arming a one-shot user hardware breakpoint at the current PC. Regset get/set helpers marshal pt_regs and optional FPU/DSP state. arch_ptrace() handles request dispatch, and do_syscall_trace_enter()/leave() are the return-to-user hooks that coordinate tracepoints, seccomp, audit, and ptrace stop behavior around syscalls.

## Dependencies
- Included headers indicate dependencies on `linux/kernel.h`, `linux/sched.h`, `linux/sched/task_stack.h`, `linux/mm.h`, `linux/smp.h`, `linux/errno.h`, `linux/ptrace.h`, `linux/user.h`, `linux/security.h`, `linux/signal.h`.

## Integration Points
Ties ptrace to perf-based user breakpoints, task register layout, seccomp/audit, ELF regsets, and the assembly syscall return path in entry-common.S.

## Risks
Ptrace touches live task state and user-visible ABI. The single-step design depends on breakpoint reprogramming being exact, and regset mistakes can corrupt user registers or mis-handle mixed FPU/DSP configurations.

## Test/Build Signals
- Build signals are successful tracepoint creation and linkage against hardware breakpoint helpers. Runtime signals are functioning GDB/strace-style tracing, correct regset reads/writes, and stable syscall-stop behavior.
