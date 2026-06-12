# Research: sources/linux/arch/mips/kernel/r4k_switch.S

## Purpose
This file provides the R4k-family low-level `resume` task-switch routine used by the scheduler.

## Important APIs/data structures
- `resume(task_struct *prev, task_struct *next, struct thread_info *next_ti)`: central assembly entry point.
- It saves `THREAD_STATUS`, preserved registers, `ra`, and restores the incoming task’s preserved state.
- It updates per-task stack protector state via `__stack_chk_guard` when configured.

## Control flow
The routine captures outgoing CP0 status, saves non-scratch registers and `ra`, optionally copies the incoming task’s stack canary into the global guard, switches `$28` to the incoming `thread_info`, restores non-scratch registers from the next task, updates the saved kernel stack pointer with `set_saved_sp`, merges selected live status bits with the saved incoming thread status, writes CP0 status, returns the previous task in `v0`, and resumes via the restored `ra`.

## Dependencies
It depends on R4k-appropriate assembly save/restore macros, thread offset constants, and CP0 status layout. It differs from the R2300 variant mainly in register-width abstractions and helper macros such as `set_saved_sp`.

## Integration points
This file is the architecture-specific leaf beneath the generic scheduler’s context-switch path. It operates on `thread_struct` state prepared in C code by `process.c`.

## Risks
As with all context-switch assembly, this code is highly sensitive to structure offsets and status-bit handling. The ordering around `$28`, stack pointer updates, and interrupt status preservation is deliberate; changing it casually risks races or corrupted task context.

## Test/build signals
Successful assembly and stable task switching are the main signals. Problems would usually surface as immediate scheduler crashes, broken preserved registers, or stack-corruption reports when stack protector is enabled.
