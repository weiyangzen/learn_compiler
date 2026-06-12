# Research: sources/linux/arch/s390/include/asm/preempt.h

## Purpose

Defines the s390 preemption-count encoding and inline helpers that combine the lowcore preempt counter with the need-reschedule bit.

## Important APIs/Data Structures

- Key macros/constants: `__ASM_PREEMPT_H`, `PREEMPT_NEED_RESCHED`, `PREEMPT_ENABLED`, `init_task_preempt_count(p)`, `init_idle_preempt_count(p, cpu)`, `__preempt_schedule()`, `__preempt_schedule_notrace()`, `__preempt_schedule()`, ....
- Callable helpers or declarations: `preempt_schedule`, `preempt_schedule_notrace`, `dynamic_preempt_schedule`, `dynamic_preempt_schedule_notrace`.
- Direct dependencies pulled into the interface: `<asm/current.h>`, `<linux/thread_info.h>`, `<asm/atomic_ops.h>`, `<asm/cmpxchg.h>`, `<asm/march.h>`.

## Control Flow

Most runtime behavior is embedded in inline helpers. Callers enter through small wrappers, the helpers manipulate registers or lowcore-backed state with inline assembly/atomic operations, and the result is returned immediately to a higher-level scheduler, locking, timekeeping, or memory-access path.

## Dependencies

It directly depends on `<asm/current.h>`, `<linux/thread_info.h>`, `<asm/atomic_ops.h>`, `<asm/cmpxchg.h>`, `<asm/march.h>` for generic kernel types, arch register definitions, or subsystem-specific helper macros. Several declarations are tightly coupled to the s390 lowcore layout, so changes in lowcore field names or offsets immediately affect this interface.

## Integration Points

This header is part of the s390 task-entry and execution model. Scheduler, signal, ptrace, and syscall code include it to agree on register state, task flags, and calling conventions.

## Risks

Inline assembly introduces register-constraint, fault-restart, and facility-detection risks that are hard to catch without architecture-specific testing. Lowcore-coupled helpers can fail catastrophically if field offsets, atomicity assumptions, or per-CPU addressing rules change.

## Test/Build Signals

The primary signal is successful inclusion and compilation from the s390 arch build, because most files here are headers with inline helpers or declarative layouts instead of standalone tests. Assembler acceptance of the embedded instruction sequences is also a direct build-time signal for this header. The source itself is 167 lines long, which is a rough indicator of scope: larger headers here usually encode broad subsystem contracts rather than one-off constants.
