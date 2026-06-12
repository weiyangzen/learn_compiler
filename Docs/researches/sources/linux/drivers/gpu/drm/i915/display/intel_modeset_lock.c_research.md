# Research: sources/linux/drivers/gpu/drm/i915/display/intel_modeset_lock.c

## Purpose
Wraps DRM modeset acquire context initialization, deadlock retry looping, backoff, lock dropping, and atomic state clearing into helper functions used by a retry macro.

## Important APIs and Data Structures
Exports `_intel_modeset_lock_begin()`, `_intel_modeset_lock_loop()`, and `_intel_modeset_lock_end()`. Uses `struct drm_modeset_acquire_ctx` and optional `struct intel_atomic_state`.

## Control Flow
Begin initializes the acquire context, attaches it to an atomic state if supplied, and seeds `ret` with `-EDEADLK` so the macro loop starts. Loop converts `-EDEADLK` to zero for the body and stops for any other result. End handles deadlock by clearing state, calling `drm_modeset_backoff()`, and rearming `ret` to `-EDEADLK` when retry should continue; otherwise it drops locks and finalizes the acquire context.

## Dependencies
Depends on DRM modeset lock helpers and i915 atomic state definitions.

## Integration Points
Used through the macro in `intel_modeset_lock.h` by code needing canonical DRM modeset deadlock retry behavior.

## Risks
The helper contract requires code inside the loop to use `continue` rather than `break` or `return` for errors so `_intel_modeset_lock_end()` runs. Failing to clear atomic state on deadlock would preserve stale object states across retries.

## Test and Build Signals
Lockdep and DRM deadlock-injection paths are useful signals. Build users of `intel_modeset_lock_ctx_retry()` and verify retry loops do not leak locks or acquire contexts.
