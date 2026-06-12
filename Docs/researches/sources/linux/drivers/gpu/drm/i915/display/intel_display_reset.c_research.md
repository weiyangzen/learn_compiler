# Research: sources/linux/drivers/gpu/drm/i915/display/intel_display_reset.c

## Purpose
`intel_display_reset.c` coordinates display state preservation around GPU/display reset. It disables active CRTCs before reset, stores a duplicated atomic modeset state for restoration, and either restores the previous state directly for reset tests or reinitializes display hardware before resuming the old state after a real display reset.

## Important APIs/data structures
The exported functions are `intel_display_reset_test()`, `intel_display_reset_prepare()`, and `intel_display_reset_finish()`. Important state lives in `struct intel_display`, especially `display->params.force_reset_modeset_test`, `display->restore.reset_ctx`, `display->restore.pending_fb_pin`, and `display->restore.modeset_state`.

The implementation uses DRM atomic helpers: `drm_modeset_acquire_ctx`, `drm_modeset_lock_all_ctx()`, `drm_modeset_backoff()`, `drm_atomic_helper_duplicate_state()`, `drm_atomic_helper_disable_all()`, `drm_atomic_helper_commit_duplicated_state()`, and `drm_atomic_state_put()`. The callback typedef `modeset_stuck_fn` lets the caller wedge or unblock a stuck modeset when framebuffer pinning is pending.

## Control flow
`intel_display_reset_prepare()` first returns false if there is no display. It checks `pending_fb_pin` and invokes the caller-supplied stuck-modeset callback if needed. It locks `mode_config.mutex`, initializes a modeset acquire context, then loops on `drm_modeset_lock_all_ctx()` until all locks are acquired or a non-deadlock error occurs. It duplicates the current state, disables all CRTCs, stores the duplicate in `display->restore.modeset_state`, and returns true to signal that `intel_display_reset_finish()` must be called.

`intel_display_reset_finish()` fetches and clears the saved state with `fetch_and_zero()`. For `test_only`, it commits the duplicate state back. For real reset, it unlocks PPS workaround registers, reinitializes display hardware, re-applies clock gating and CX0 PLL power-saving workarounds, initializes HPD, resumes the display driver with the saved state, then disables HPD polling. It always releases the atomic state and modeset locks when applicable.

## Dependencies
The reset path depends on DRM atomic modesetting, i915 display core state, display hardware init/resume functions, hotplug, panel power sequencing, clock gating, CX0 PHY workarounds, and utility macros. `HAS_DISPLAY()` gates the path for displayless devices.

## Integration points
This file is integrated with the wider GPU reset flow. The prepare side must run before hardware reset, and the finish side must run afterward if prepare returned true. It also integrates with test-only reset modes via `force_reset_modeset_test`, with framebuffer pinning recovery through `modeset_stuck_fn`, and with display driver resume through `__intel_display_driver_resume()`.

## Risks
Lock lifetime is critical: errors after `mode_config.mutex` and modeset locks are acquired still require `intel_display_reset_finish()` to release them. The duplicate state must not be lost or double-freed. Hardware reinitialization order matters because HPD, PPS, clock gating, and PLL workarounds affect subsequent state restore. Reset during pending framebuffer pinning can otherwise deadlock modeset teardown.

## Test/build signals
Compile signals include the reset header prototype matching the C implementation and availability of all display init helpers. Runtime signals include successful GPU reset recovery, no lockdep warnings around modeset locks, no leaked atomic state, and restored modes after forced reset modeset testing. Failures usually appear as DRM errors about duplicating state, disabling CRTCs, or restoring old state.
