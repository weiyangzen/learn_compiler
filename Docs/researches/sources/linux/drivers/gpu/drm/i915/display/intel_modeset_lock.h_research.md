# Research: sources/linux/drivers/gpu/drm/i915/display/intel_modeset_lock.h

## Purpose
Declares modeset-lock retry helpers and defines the `intel_modeset_lock_ctx_retry()` loop macro.

## Important APIs and Data Structures
Forward-declares `struct drm_modeset_acquire_ctx` and `struct intel_atomic_state`. Declares the three underscored helper functions and the retry macro taking `(ctx, state, flags, ret)`.

## Control Flow
The macro expands to a `for` loop that initializes an acquire context, enters the body while deadlock retry is requested, and finalizes/backoffs after each body execution. The comment requires using `continue` for errors inside the block.

## Dependencies
Header-level dependency is Linux types; implementation depends on DRM modeset locking.

## Integration Points
Used by atomic and modeset code that needs consistent `-EDEADLK` backoff handling.

## Risks
The macro is control-flow sensitive. `break` or `return` inside the body bypasses cleanup, so users must follow the documented pattern.

## Test and Build Signals
Build all macro users and run lockdep/deadlock retry tests to confirm acquire contexts are finalized.
