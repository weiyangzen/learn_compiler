# Research: sources/linux/include/linux/scs.h

## Purpose
This header declares Shadow Call Stack support for kernels built with `CONFIG_SHADOW_CALL_STACK`. It manages per-task shadow stack allocation, initialization, reset, release, corruption checking, and dynamic enablement state.

## Important APIs/Data Structures
The main macros are `SCS_ORDER`, `SCS_SIZE`, `GFP_SCS`, `SCS_END_MAGIC`, `task_scs(tsk)`, and `task_scs_sp(tsk)`. Exported functions under the feature include `scs_alloc()`, `scs_free()`, `scs_init()`, `scs_prepare()`, and `scs_release()`. Inline helpers include `scs_task_reset()`, `__scs_magic()`, `task_scs_end_corrupted()`, `scs_is_dynamic()`, and `scs_is_enabled()`.

## Control Flow
When enabled, task creation prepares a shadow stack with `scs_prepare()`, task reuse resets the pointer with `scs_task_reset()`, and task teardown releases storage with `scs_release()`. The final word of the allocation holds `SCS_END_MAGIC`; `task_scs_end_corrupted()` compares the current shadow stack pointer and magic value to detect overflow or corruption. Dynamic SCS uses a static key to decide whether protection is active.

## Dependencies
The file depends on allocation flags, poison-pointer constants, task/thread-info access, and page-size definitions from `linux/gfp.h`, `linux/poison.h`, `linux/sched.h`, and `linux/sizes.h`. It conditionally references `CONFIG_DYNAMIC_SCS`.

## Integration Points
This header integrates scheduler task lifecycle code, architecture shadow-call-stack instrumentation, and hardening checks. The task macros expect architecture thread info to provide `scs_base` and `scs_sp`.

## Risks
Pointer arithmetic on `void *` and direct task-thread fields are architecture-sensitive. Incorrect allocation size or missing reset can corrupt return-address protection. Dynamic SCS callers must not assume protection is active unless `scs_is_enabled()` says so.

## Test/Build Signals
With `CONFIG_SHADOW_CALL_STACK=n`, all APIs compile to harmless stubs. With it enabled, build failures point to missing thread-info SCS fields or static-key support. Runtime signals include successful task creation, no SCS magic corruption reports, and expected dynamic enablement behavior.
