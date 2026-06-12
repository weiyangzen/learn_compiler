# Research: sources/linux/arch/sh/kernel/entry-common.S

## Purpose
Common SH exception, interrupt return, and syscall entry/exit assembly path. It is the control-flow bridge between raw trap entry and higher-level C work processing.

## Important APIs/Data Structures
- Key entry labels: `exception_error`, `ret_from_irq`, `resume_kernel`, `resume_userspace`, `system_call`

## Control Flow
The assembly saves registers, dispatches exceptions or system calls, and then funnels execution through labels such as ret_from_exception, ret_from_irq, resume_kernel, resume_userspace, and syscall_exit. Along the way it checks reschedule and signal work bits, handles syscall tracing hooks, and restores user context via __restore_all.

## Dependencies
- Included headers indicate dependencies on `asm/dwarf.h`.

## Integration Points
Calls into scheduler and syscall-tracing helpers, relies on do_notify_resume()/do_syscall_trace_enter()/do_syscall_trace_leave() from C files in this subset, and defines key return labels referenced by unwinding and process setup code.

## Risks
Entry code is highly sensitive to register layout, thread flags, and ABI conventions. A small save/restore or branch mistake can corrupt user context, lose signals, or break every syscall on the architecture.

## Test/Build Signals
- Build signal is successful assembly of the exported entry labels. Runtime signals are basic architecture viability: working syscalls, preemption/return-to-user processing, signal delivery, and unwinders recognizing labels like ret_from_irq.
- Assembly-specific signal: the named ENTRY labels must assemble and link at the expected addresses.
