# Research: sources/linux/arch/microblaze/kernel/ptrace.c

## Purpose
Implements ptrace register access and syscall-entry/exit tracing hooks for MicroBlaze.

## Important APIs/Data Structures
Core entry points are `arch_ptrace()`, `do_syscall_trace_enter()`, `do_syscall_trace_leave()`, and `ptrace_disable()`. The helper `reg_save_addr()` maps a ptrace offset to a saved register slot within `struct pt_regs`.

## Control Flow
`arch_ptrace()` handles `PTRACE_PEEKUSR` and `PTRACE_POKEUSR` by either returning a few synthetic text/data metadata values or reading/writing a word-aligned slot inside the saved register frame. Other requests fall through to `ptrace_request()`. `do_syscall_trace_enter()` enforces strict seccomp, reports syscall entry to ptrace if requested, and feeds audit logging. `do_syscall_trace_leave()` reports syscall exit when single-step or syscall tracing is active.

## Dependencies
Depends on ptrace core, seccomp, audit, syscall headers, and `struct pt_regs` layout from generated offsets.

## Integration Points
Called from the syscall assembly entry path in `entry.S`. User debuggers observe and modify register state through these helpers.

## Risks
Register access is intentionally direct and assumes the saved frame layout is stable. The disabled cache-flush writeback path in the file comment hints at possible coherency concerns on write-back systems if code-related registers are poked.

## Test/Build Signals
Runtime signals are debugger register access, seccomp enforcement, and syscall tracing/audit events. Debug logging exists for `PEEKUSR/POKEUSR`.
