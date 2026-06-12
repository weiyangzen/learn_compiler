# Research: sources/linux/arch/arm/kernel/suspend.c

## Purpose
This file implements the C-side ARM CPU suspend orchestration around the assembly save/restore paths.

## Important APIs/data structures
- `cpu_suspend(unsigned long arg, int (*fn)(unsigned long))`.
- `__cpu_suspend_save(u32 *ptr, u32 ptrsz, u32 sp, u32 *save_ptr)`.
- Early allocator `cpu_suspend_alloc_sp()`.
- Shared data object `sleep_save_sp` declared in `sleep.S`.

## Control flow
`cpu_suspend()` checks for a valid idmap page directory under MMU builds, optionally enables TTBR0 PAN-friendly uaccess, pauses function-graph tracing, and calls the assembly `__cpu_suspend()` path with the current CPU’s logical MPIDR. On successful resume it restores the active mm, flushes predictors/TLBs, and reruns bug checks.

`__cpu_suspend_save()` stores the physical idmap pgd, saved SP, and physical resume function into the save block, delegates CPU-specific register save to `cpu_do_suspend()`, flushes caches to the level of unification, then explicitly cleans both the context block and the pointer stash out to outer cache/main memory so MMU-off resume code can retrieve them safely.

`cpu_suspend_alloc_sp()` allocates the per-MPIDR-hash array of physical save-context pointers and publishes its virtual and physical addresses into `sleep_save_sp`.

## Dependencies
- Assembly suspend/resume path from `sleep.S`.
- ARM idmap/MMU/cache helpers.
- CPU bug re-check logic and function graph tracer pause/unpause.

## Integration points
- Called by platform/system suspend code.
- Shares saved-context pointer infrastructure with `sleep.S` and MPIDR hash state from `setup.c`.

## Risks
- Resume depends on physical visibility of both the context block and its pointer stash while the MMU is off.
- Trace and PAN/uaccess state transitions must be balanced across suspend failures and resumes.

## Test/build signals
- Config-sensitive to `CONFIG_MMU`, `CONFIG_CPU_TTBR0_PAN`, and tracing options.
- Runtime validation is successful CPU suspend/resume without stale MMU state, missing context, or cache-induced resume failures.
