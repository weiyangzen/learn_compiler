# Research: sources/linux/arch/alpha/kernel/ptrace.c

## Purpose
This file implements Alpha-specific ptrace behavior, register access, software breakpoint management for single-stepping, and syscall-entry/syscall-exit tracing glue.

## Important APIs/Data Structures
The central data model is Alpha’s saved process frame layout: `struct pt_regs`, `struct switch_stack`, and FPU state in `thread_info`. The `regoff[]` table maps ptrace register numbers to saved-stack offsets, with special cases for stack pointer, unique/TLS register, and invalid entries.

Key APIs are `arch_ptrace()`, `ptrace_set_bpt()`, `ptrace_cancel_bpt()`, `user_enable_single_step()`, `user_disable_single_step()`, `ptrace_disable()`, `syscall_trace_enter()`, and `syscall_trace_leave()`. Helpers `get_reg_addr()`, `get_reg()`, `put_reg()`, `read_int()`, and `write_int()` provide low-level access.

## Control Flow
Register-oriented ptrace requests go through `arch_ptrace()`. `PTRACE_PEEKUSR` and `PTRACE_POKEUSR` route to `get_reg()` and `put_reg()`. Memory peeks/pokes use `ptrace_access_vm()` or `generic_ptrace_pokedata()`. `PTRACE_GETREGSET` and `PTRACE_SETREGSET` currently support only `NT_PRSTATUS`, exposing the raw `pt_regs` image through the generic regset ABI.

Single-step emulation uses a software breakpoint (`BREAKINST`). `ptrace_set_bpt()` finds the next instruction locations from the child’s current PC and branch state, saves original words, and patches breakpoints into userspace text. `ptrace_cancel_bpt()` restores the original instructions. Signal handling code in `signal.c` calls these helpers to suspend and later reinstate breakpoints around signal delivery.

Syscall tracing enters through `syscall_trace_enter()`, which coordinates ptrace, seccomp, and audit. It can cancel the syscall by forcing `-ENOSYS` semantics and setting the syscall number to `-1`. `syscall_trace_leave()` emits the matching exit notification.

## Dependencies
The file depends on the generic ptrace core, task stack helpers, FPU register access helpers, seccomp, audit, and Alpha syscall/register conventions.

## Integration Points
It integrates with signal delivery through the breakpoint helpers, with generic ptrace through `arch_ptrace()`, and with Alpha syscall entry/exit assembly through `syscall_trace_enter()` and `syscall_trace_leave()`.

## Risks
This code rewrites user instructions and decodes Alpha branch behavior, so small mistakes break debugging or user execution. The raw `pt_regs` regset exposure is simple but brittle if the saved-register ABI changes. Security-sensitive paths also pass through seccomp and ptrace ordering in syscall tracing.

## Test/Build Signals
Build signals include successful linkage of syscall trace hooks and ptrace helpers declared in `proto.h`. Runtime coverage comes from GDB register access, breakpoints, single-step behavior, ptrace syscall tests, and seccomp/ptrace interaction tests that mutate syscall number, PC, or return value.
