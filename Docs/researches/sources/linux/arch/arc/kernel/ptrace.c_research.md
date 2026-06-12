# Research: sources/linux/arch/arc/kernel/ptrace.c

## Purpose
Implements ARC ptrace register mapping, regset get/set handlers, and syscall trace hook plumbing.

## Important APIs/Data Structures
- The file is mostly build or ABI metadata rather than a function-heavy implementation unit.

## Control Flow
Static offset tables map symbolic names to `pt_regs` offsets. Regset handlers marshal scratch, callee, and ARCv2 extension registers between kernel state and UAPI layouts, while `arch_ptrace()` handles ARC-specific requests such as `PTRACE_GET_THREAD_AREA`.

## Dependencies
- Includes: <linux/ptrace.h>, <linux/sched/task_stack.h>, <linux/regset.h>, <linux/unistd.h>, <linux/elf.h>, <trace/events/syscalls.h>

## Integration Points
Bridges `pt_regs`, UAPI `user_regs_struct`, generic regset code, tracepoints, and syscall tracing.

## Risks
Any mismatch between internal register layouts and user-visible regsets breaks ptrace, core dumps, debuggers, or signal context restoration.

## Test/Build Signals
Covered by ptrace/gdb workflows, regset notes, and syscall tracepoint users.
