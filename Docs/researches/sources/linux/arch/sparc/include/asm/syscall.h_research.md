# Research: sources/linux/arch/sparc/include/asm/syscall.h

## Purpose
SPARC syscall-register accessors that let generic tracing/audit code interpret `pt_regs` correctly.

## Important APIs/Data Structures
- Exported or inline entry points: `pt_regs_is_syscall`, `syscall_set_error`, `syscall_clear_error`.
- Important data structures/types: `task_struct`, `pt_regs`.

## Control Flow
The flow is register decoding and result encoding. Generic tracing, audit, seccomp, and restart logic call these helpers to identify whether a trap frame is a syscall frame, extract the syscall number or arguments, and mark success or failure by manipulating the architecture carry bits.

## Dependencies
- Direct includes: `<uapi/linux/audit.h>`, `<linux/kernel.h>`, `<linux/compat.h>`, `<linux/sched.h>`, `<asm/ptrace.h>`, `<asm/thread_info.h>`.
- UAPI coupling is explicit, so user-visible ABI drift matters.
- Several symbols are declarations only, so link-time satisfaction from other SPARC objects is required.

## Integration Points
The main consumers are generic syscall tracing, seccomp, audit, restart, and ptrace code that must read or rewrite syscall state in an arch-correct way.

## Risks
- Most symbols here are low-level ABI or MM contracts, so even small field or bit changes can silently break assembly code or generic helpers that assume exact layouts.
- The header is macro-heavy, which increases the chance of type surprises, double evaluation, or include-order coupling if callers are not disciplined.

## Test/Build Signals
This is a SPARC header with include guards and mostly compile-time surface area, so the first build signal is successful inclusion in the architecture objects that consume it. Any build or export step that checks UAPI compatibility is relevant because some definitions are shared with user space.
