# Research: sources/linux/include/asm-generic/preempt.h

## Purpose
Defines generic preemption-count accessors and need-resched helpers backed by `current_thread_info()`.

## Important APIs/Data Structures
- Inline functions: `PREEMPT_ENABLED`, `preempt_count_set`, `set_preempt_need_resched`, `clear_preempt_need_resched`, `test_preempt_need_resched`, `__preempt_count_add`, `__preempt_count_sub`, `__preempt_count_dec_and_test`, `can`.
- Macros and aliases: `PREEMPT_ENABLED`, `init_task_preempt_count(p)`, `init_idle_preempt_count(p, cpu)`, `__preempt_schedule()`, `__preempt_schedule_notrace()`, `__preempt_schedule()`, `__preempt_schedule_notrace()`.
- Data declarations: 2 extern declaration(s).

## Control Flow
Callers enter through the inline helpers (`PREEMPT_ENABLED()`, `preempt_count_set()`, `set_preempt_need_resched()`, `clear_preempt_need_resched()`, `test_preempt_need_resched()`, `__preempt_count_add()`, `__preempt_count_sub()`, `__preempt_count_dec_and_test()`...); those helpers usually reduce to arithmetic on arguments, architecture hook calls, or fallback macros at compile time. Configuration branches visible here include `CONFIG_HAVE_PREEMPT_DYNAMIC_KEY`, `CONFIG_PREEMPTION`, `CONFIG_PREEMPT_DYNAMIC`. Ordering-sensitive paths rely on barrier or atomic primitives rather than ordinary C sequencing.

## Dependencies
- Includes: `<linux/thread_info.h>`.
- Configuration symbols: `CONFIG_HAVE_PREEMPT_DYNAMIC_KEY`, `CONFIG_PREEMPTION`, `CONFIG_PREEMPT_DYNAMIC`.

## Integration Points
It is part of the low-level concurrency substrate and relies on exact memory-ordering semantics. Integration is mainly through external definitions supplied by architecture or core kernel object files, macro aliases consumed by generic kernel headers, inline APIs compiled into call sites. Consumers depend on the exact symbol names and on whether architecture headers define overrides before this file is included.

## Risks
- Memory ordering and concurrency semantics are part of the ABI; replacing an atomic, barrier, or interrupt-state operation with a plain access can introduce races that tests may only expose under SMP or preemption stress.

## Test/Build Signals
- Primary validation is compile coverage under architectures that include this asm-generic header, with both default fallback and architecture-override configurations where applicable.
- Build matrices should toggle visible configuration branches such as `CONFIG_HAVE_PREEMPT_DYNAMIC_KEY`, `CONFIG_PREEMPTION`, `CONFIG_PREEMPT_DYNAMIC`.
- Runtime confidence comes from lock/atomic, futex, scheduler, and sanitizer stress tests that exercise SMP and instrumentation-sensitive paths.
