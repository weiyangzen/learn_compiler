# Research: sources/linux/kernel/kstack_erase.c

## Purpose
`kstack_erase.c` implements the STACKLEAK/KSTACK_ERASE runtime logic. It tracks the lowest stack pointer reached during syscall execution and poisons the used portion of the task stack before returning to userspace, reducing information leaks and exposure from uninitialized stack data.

## Important APIs and Data Structures
- Erase entrypoints: `stackleak_erase()`, `stackleak_erase_on_task_stack()`, and `stackleak_erase_off_task_stack()`.
- Stack-depth instrumentation hook: `__sanitizer_cov_stack_depth()`.
- Runtime-disable support: `stack_erasing_bypass` static key and `stack_erasing_sysctl()` when configured.
- Uses task fields such as `current->lowest_stack` and optionally `current->prev_lowest_stack`.

## Control Flow
Instrumentation calls `__sanitizer_cov_stack_depth()` to update `current->lowest_stack` when a lower aligned stack pointer is observed. On syscall exit, an architecture entry path calls one of the erase functions. The shared `__stackleak_erase()` computes task-stack bounds, finds the top of the existing poison region, poisons the used range up to either the current stack pointer or the top of the task stack, and resets `lowest_stack` for the next syscall.

When runtime disabling is enabled, the sysctl toggles a static branch. If disabled, erase entrypoints return immediately.

## Dependencies
The file depends on `<linux/kstack_erase.h>` for stack bounds and poison helpers, kprobes/noinstr annotations, static keys, sysctl, and architecture-provided `current_stack_pointer`, `on_thread_stack()`, and optional `__stackleak_poison`.

## Integration Points
- Called from low-level architecture syscall/entry code.
- Compiler instrumentation calls `__sanitizer_cov_stack_depth()`; the symbol is exported.
- Optional `/proc/sys/kernel/stack_erasing` controls runtime behavior.
- Metrics can be observed through `current->prev_lowest_stack` when `CONFIG_KSTACK_ERASE_METRICS` is enabled.

## Risks
- Erasing while running on the task stack must not clobber active frames; the code relies on stable stack-pointer assumptions and `noinstr`.
- Incorrect stack bounds or poison search depth can corrupt kernel stack state or leave sensitive data unerased.
- Runtime disable is security-sensitive and restricted to mode `0600`.

## Test/Build Signals
- Build with `CONFIG_KSTACK_ERASE`, runtime disable, sysctl, and metrics variants.
- Runtime validation should confirm stack erasing toggles through the sysctl and that `lowest_stack` resets after syscall returns.
- Sanitizer/instrumentation builds should confirm `CONFIG_KSTACK_ERASE_TRACK_MIN_SIZE <= KSTACK_ERASE_SEARCH_DEPTH`.
