# Research: sources/linux/kernel/livepatch/transition.h

## Purpose
`transition.h` declares the internal transition control API for the livepatch consistency model.

## Important APIs and Data Structures
The header exports `extern struct klp_patch *klp_transition_patch`, which identifies the patch currently being transitioned. It declares `klp_init_transition()`, `klp_cancel_transition()`, `klp_start_transition()`, `klp_try_complete_transition()`, `klp_reverse_transition()`, and `klp_force_transition()`.

## Control Flow
The intended lifecycle is initialize, start, repeatedly try completion, and either complete, reverse, cancel before start, or force. The header does not encode this order, so callers must respect the transition state machine implemented in `transition.c`.

## Dependencies
It depends on `<linux/livepatch.h>` for `struct klp_patch` and transition state constants used by callers.

## Integration Points
`core.c` calls these functions from patch enable/disable, sysfs `enabled` reversal, sysfs `force`, and error paths. `state.c` observes `klp_transition_patch` to resolve previous semantic states.

## Risks
The API exposes powerful operations with strict preconditions. `klp_cancel_transition()` is only valid before a started enable transition, while `klp_force_transition()` can break livepatch consistency and must remain admin-triggered.

## Test/Build Signals
Compile checks ensure the livepatch core and state code agree on transition symbols. Runtime validation should cover enable, disable, reversal during an active transition, forced transition, and cleanup after replaced patches.
