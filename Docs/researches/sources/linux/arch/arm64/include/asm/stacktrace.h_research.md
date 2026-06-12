# Research: sources/linux/arch/arm64/include/asm/stacktrace.h

## Purpose
This header defines the arm64-specific stack regions that the unwinder may traverse and supplies helpers for identifying IRQ, task, overflow, SDEI, and EFI runtime stacks.

## Important APIs/data structures
Important exports are `dump_backtrace()`, percpu declarations `irq_stack_ptr` and `overflow_stack`, stack-info helpers `stackinfo_get_irq()`, `stackinfo_get_task()`, `stackinfo_get_overflow()`, `stackinfo_get_sdei_normal()`, `stackinfo_get_sdei_critical()`, `stackinfo_get_efi()`, and predicates `on_irq_stack()` and `on_task_stack()`. The macro `on_thread_stack()` checks whether the current SP lies within the current task stack.

## Control flow
The helpers all compute `[low, high)` bounds for specific stack classes. SDEI helpers compile to real per-CPU stack lookups only when `CONFIG_ARM_SDE_INTERFACE` is enabled; otherwise they return `stackinfo_get_unknown()`. EFI stack support is similarly gated on `CONFIG_EFI`.

## Dependencies
It depends on `asm/stacktrace/common.h` for the shared `stack_info` contract, on `asm/sdei.h` for SDEI stack size, and on task-stack helpers, percpu infrastructure, and pointer-auth/ptrace definitions from surrounding headers.

## Integration points
The arm64 unwinder, crash/backtrace code, and entry/overflow/SDEI stack handling all use these helpers. They provide the set of candidate stacks that `unwind_find_stack()` in the common header can search.

## Risks
Incorrect bounds or wrong per-CPU pointers would cause the unwinder to reject valid stacks or walk into invalid memory. Because arm64 supports multiple nested stack classes, omission of one stack type can break stack traces only in specific contexts such as SDEI or EFI runtime calls.

## Test/build signals
Validation comes from reliable backtraces in normal task, IRQ, overflow, SDEI, and EFI contexts across the relevant configs. There are no built-in assertions here, so failures surface through unwinder errors or missing frames.
