# Research: sources/linux/include/linux/livepatch_sched.h

## Purpose
Provides scheduler-side hooks used by livepatch transitions to encourage tasks to switch patch state at safe points.

## Important APIs/Data Structures
When `CONFIG_LIVEPATCH` is enabled, declares `__klp_sched_try_switch()` and `DECLARE_STATIC_KEY_FALSE(klp_sched_try_switch_key)`. Inline `klp_sched_try_switch(struct task_struct *curr)` checks the static key and current task state.

## Control Flow
The fast path is a static-branch check. If the key is enabled and `curr->__state` includes `TASK_FREEZABLE`, the scheduler calls into `__klp_sched_try_switch()`. Without livepatch, the inline function is empty.

## Dependencies
Includes `jump_label.h` and `sched.h`; uses `READ_ONCE`, task state bits, and static keys.

## Integration Points
Integrated into scheduler paths that can opportunistically complete livepatch task transitions. It complements task-level helpers declared in `livepatch.h`.

## Risks
This hook is intentionally on a hot path, so the static key must remain cheap when inactive. State checks must be conservative to avoid switching at unsafe points or missing eligible freezable tasks.

## Test/Build Signals
Build varies with `CONFIG_LIVEPATCH`. Runtime signals include static key toggling during livepatch transitions and successful task convergence without measurable scheduler overhead when disabled.
