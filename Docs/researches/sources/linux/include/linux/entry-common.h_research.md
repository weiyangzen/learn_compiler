# Research: sources/linux/include/linux/entry-common.h

## Purpose
Defines common syscall entry and exit sequencing used by architectures to transition safely between user mode and kernel syscall handling.

## Important APIs/Data Structures
Macros `SYSCALL_WORK_ENTER` and `SYSCALL_WORK_EXIT` collect syscall-work bits. Key helpers are `arch_ptrace_report_syscall_entry()`, `syscall_enter_audit()`, `syscall_trace_enter()`, `syscall_enter_from_user_mode_work()`, `syscall_enter_from_user_mode()`, `report_single_step()`, `arch_ptrace_report_syscall_exit()`, `syscall_exit_work()`, `syscall_exit_to_user_mode_work()`, and `syscall_exit_to_user_mode()`.

## Control Flow
Entry starts from architecture code with IRQs disabled, calls `enter_from_user_mode()`, enables IRQs inside instrumentation, processes syscall user dispatch, rseq slice handling, ptrace, seccomp, tracepoints, and audit, then returns a possibly changed syscall number or `-1`. Exit runs rseq debug, audit, tracepoint, and ptrace work once, disables IRQs, runs user-mode preparation, and completes `exit_to_user_mode()`.

## Dependencies
Includes audit, IRQ entry, livepatch, ptrace, resume-user-mode, seccomp, sched, and architecture syscall/entry headers.

## Integration Points
Used by architecture syscall entry code, ptrace/seccomp/audit/rseq/tracepoint subsystems, and common return-to-user handling.

## Risks
Ordering is security-sensitive: user dispatch precedes other tracing, seccomp follows ptrace, and exit work must run exactly once. IRQ/instrumentation state assumptions are strict.

## Test/Build Signals
Signals include syscall tracing tests, seccomp and ptrace interactions, audit logs, rseq tests, lockdep IRQ warnings, and architecture builds using common entry code.
