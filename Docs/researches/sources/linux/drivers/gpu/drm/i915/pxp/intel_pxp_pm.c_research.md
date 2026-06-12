# Research: sources/linux/drivers/gpu/drm/i915/pxp/intel_pxp_pm.c

## Purpose
Provides PXP hooks for system suspend/resume and runtime suspend/resume.

## Important APIs/data structures
Exports `intel_pxp_suspend_prepare()`, `intel_pxp_suspend()`, `intel_pxp_resume_complete()`, `intel_pxp_runtime_suspend()`, and `intel_pxp_runtime_resume()`. Operates on `arb_is_valid`, `hw_state_invalidated`, backend component presence, and runtime PM refs.

## Control flow
Suspend prepare ends PXP and invalidates protected contexts. Suspend disables PXP HW under runtime PM and clears invalidation state. Resume initializes HW if enabled and backend is present, taking a wakeref for system resume but not runtime resume. Runtime suspend marks the arb session invalid, disables HW, and clears invalidation state.

## Dependencies
Depends on PXP core, IRQ/session helpers, runtime PM scoped wakerefs, and engine presence checks for GSC-CS backend.

## Integration points
Called from broader i915 PM flows to ensure protected sessions do not survive power transitions with stale keys.

## Risks
TEE component unbind/rebind across S3 means resume may defer hardware init until component bind. Missing invalidation would allow contexts or objects to use stale keys after suspend.

## Test/build signals
Runtime behavior appears as PXP end/teardown logs, disabled interrupts, invalidated contexts, or deferred init when no TEE component is bound.
