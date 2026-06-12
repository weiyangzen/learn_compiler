# Research: sources/linux/kernel/livepatch/transition.c

## Purpose
`transition.c` implements the livepatch consistency model. It moves all tasks and idle tasks from an initial patch state to a target patch state while avoiding execution stacks that still contain functions being patched or unpatched.

## Important APIs and Data Structures
Key globals are `klp_transition_patch`, `klp_target_state`, `klp_signals_cnt`, per-CPU `klp_stack_entries`, delayed `klp_transition_work`, and the static key `klp_sched_try_switch_key`. Internal/public livepatch APIs include `klp_init_transition()`, `klp_start_transition()`, `klp_try_complete_transition()`, `klp_reverse_transition()`, `klp_force_transition()`, `klp_cancel_transition()`, `klp_update_patch_state()`, `__klp_sched_try_switch()`, and `klp_copy_process()`.

## Control Flow
Initialization sets every task to the initial state, marks each patched function as in-transition, and publishes the target state with memory barriers. Starting a transition sets `TIF_PATCH_PENDING` on tasks and idle tasks. Completion repeatedly checks task stacks with reliable stack traces, switches safe tasks, wakes or signals stragglers, and finally cleans up ftrace stacks, callbacks, task states, and replaced patches.

## Dependencies
It depends on scheduler hooks, task iteration, reliable stack traces, ftrace stack data from `patch.c`, livepatch core callbacks, static keys, workqueues, CPU hotplug locking, and RCU-style synchronization.

## Integration Points
`core.c` drives transitions during enable, disable, sysfs reversal, force, and error cancellation. `patch.c`'s ftrace handler reads `current->patch_state` and `func->transition` values set here.

## Risks
Memory ordering is central. Wrong barriers can make ftrace pick a function for the wrong task state. Architectures without reliable stacks may never complete naturally. Forced transitions intentionally break the consistency model and are marked through `patch->forced`.

## Test/Build Signals
Signals include transition start/complete notices, debug messages for running or blocked tasks, delayed retries, fake signal delivery after timeout, and livepatch tests covering reversal, force, fork, idle tasks, and no-reliable-stack behavior.
