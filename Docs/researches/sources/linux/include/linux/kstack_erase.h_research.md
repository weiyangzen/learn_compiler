# Research: sources/linux/include/linux/kstack_erase.h

## Purpose
This header declares stack erasure support used to reduce kernel stack data lifetime and track low stack usage for stackleak-style hardening.

## Important APIs/Data Structures
Constants `KSTACK_ERASE_POISON` and `KSTACK_ERASE_SEARCH_DEPTH` define poison value and scan depth. Inline helpers compute low/high erasable bounds and find the top of the poisoned region. `stackleak_task_init()` initializes per-task lowest-stack tracking. Assembly-callable entry points include `stackleak_erase()`, `stackleak_erase_on_task_stack()`, `stackleak_erase_off_task_stack()`, and `__sanitizer_cov_stack_depth()`.

## Control Flow
At task creation, stackleak initializes tracking fields. On configured exit/entry paths, erase routines locate the used stack region and overwrite eligible stack slots, preserving stack end magic and excluding pt_regs. The poison scan avoids re-erasing already poisoned regions unnecessarily.

## Dependencies
It depends on task stack helpers, scheduler task structures, stacktrace support, linkage attributes, and `CONFIG_KSTACK_ERASE` plus optional metrics.

## Integration Points
It integrates with architecture entry/exit code, stack depth sanitizer callbacks, task creation, and hardening configuration.

## Risks
Bounds must not corrupt `STACK_END_MAGIC` or `pt_regs`. The poison value must fall into an unused virtual address hole for the platform. Erase routines are `noinstr`/calling-convention sensitive.

## Test/Build Signals
Tests should cover configured and disabled builds, task stack initialization, stack erasure bounds, metrics updates, architecture entry integration, and absence of pt_regs/end-of-stack corruption.
