# Research: sources/linux/drivers/gpu/drm/i915/selftests/intel_scheduler_helpers.c

## Purpose
Provides small scheduler-policy helpers for i915 selftests that need to find an engine, temporarily modify scheduling/reset policy, restore it, or wait for a request.

## Important APIs/Data Structures
- `intel_selftest_find_any_engine()`: returns the first engine in a GT or logs failure.
- `intel_selftest_modify_policy()`: saves current policy and applies `SELFTEST_SCHEDULER_MODIFY_FAST_RESET` or `SELFTEST_SCHEDULER_MODIFY_NO_HANGCHECK`.
- `intel_selftest_restore_policy()`: restores saved reset, flags, timeslice, and preempt timeout.
- `intel_selftest_wait_for_rq()`: waits up to `WAIT_FOR_RESET_TIME_MS`.

## Control Flow
Modify first snapshots engine/i915 policy into `intel_selftest_saved_policy`, then switches on modification type. Fast reset enables reset mode 2, forced preemption, and reduced timeslice/preempt timeout; no-hangcheck sets preempt timeout to zero. If the engine uses GuC, global policies are pushed and rollback occurs on update failure. Restore reverses saved fields and updates GuC policy if needed.

## Dependencies
Depends on GT/engine iteration, i915 request waiting, engine flags/properties, GuC policy update, and declarations from `selftests/intel_scheduler_helpers.h`.

## Integration Points
Used by scheduler and reset-oriented selftests outside this exact file list to shorten hangs, force reset behavior, or safely restore driver policy after tests.

## Risks
Policy changes affect live engine behavior and must always be restored. GuC policy update failure can leave tests unable to exercise the intended mode. `NO_HANGCHECK` removes a safety mechanism and should be tightly scoped.

## Test/Build Signals
Runtime failures include invalid modification type logs and GuC policy update errors. Request wait returns the underlying negative wait result on timeout or interruption. Build failures indicate scheduler helper header or engine property drift.
