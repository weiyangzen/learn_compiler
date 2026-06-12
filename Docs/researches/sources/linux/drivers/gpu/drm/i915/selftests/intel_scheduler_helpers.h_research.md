# Research: sources/linux/drivers/gpu/drm/i915/selftests/intel_scheduler_helpers.h

## Purpose
This header declares helper contracts used by i915 scheduler selftests to find a usable engine, temporarily change scheduling policy, restore it, and wait for requests. It contains declarations only, so its role is to stabilize shared selftest APIs rather than implement scheduling behavior.

## Important APIs/data structures
`struct intel_selftest_saved_policy` stores the engine scheduling state that a test may need to restore: flags, reset policy, timeslice, and preemption timeout. `enum selftest_scheduler_modify` names supported test mutations: disabling hangcheck and enabling fast reset. Public helpers are `intel_selftest_find_any_engine()`, `intel_selftest_modify_policy()`, `intel_selftest_restore_policy()`, and `intel_selftest_wait_for_rq()`.

## Control flow
Callers are expected to locate an engine, save and modify its policy before the test body, wait for any submitted request when needed, then restore the original policy through the saved-policy object.

## Dependencies
The header includes only `<linux/types.h>` and forward-declares `i915_request`, `intel_engine_cs`, and `intel_gt`.

## Integration points
It integrates with scheduler selftest implementations that operate on GT engines and request completion.

## Risks
The main risk is failing to restore policy after a failing test, leaving later selftests with altered scheduling behavior.

## Test/build signals
Build coverage comes from selftest compilation. Runtime signal comes from scheduler selftests that use these helpers without leaking modified hangcheck/reset/timing policy.
