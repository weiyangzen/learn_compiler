# Research: sources/linux/arch/loongarch/kernel/switch.S

## Purpose
Implements the low-level `__switch_to` context switch for LoongArch, saving/restoring non-scratch CPU state and switching stack/thread context.

## Important APIs/data structures
- `__switch_to(task_struct *prev, task_struct *next, struct thread_info *next_ti, void *sched_ra, void *sched_cfa)` is the sole exported routine.
- Generated offsets like `THREAD_CSRPRMD`, `THREAD_SCHED_RA`, and `TASK_STACK_CANARY` tie the assembly to `task_struct` and `thread_struct`.

## Control flow
- The routine saves current `CSR_PRMD` into the outgoing task, then uses `cpu_save_nonscratch` to store callee-saved architectural state.
- It records scheduler return metadata, updates the stack canary on relevant builds, switches `tp` to the incoming `thread_info`, restores the incoming task’s non-scratch state, recomputes saved stack pointer state, restores incoming `CSR_PRMD`, and returns.

## Dependencies
- Assembly macros for saving/restoring non-scratch state, generated structure offsets, and stack protector support.
- Higher-level task setup in `process.c`.

## Integration points
- Sits directly on the scheduler fast path and must match how `copy_thread()` and `thread_struct` fields are populated.

## Risks
- Any offset mismatch or macro ABI drift will break context switching catastrophically.
- Partial CSR handling assumes only `PRMD` needs direct swap here.

## Test/build signals
- System-wide task switching, scheduler stability, and preserved callee-saved state are the runtime proof.
