# Research: sources/linux/include/drm/drm_modeset_lock.h

## Purpose
`drm_modeset_lock.h` declares DRM modeset locking helpers built around wound/wait mutexes. They allow atomic and legacy KMS code to acquire multiple modeset locks with deadlock detection, backoff, and retry.

## Important APIs/Data Structures
- `struct drm_modeset_acquire_ctx` wraps `ww_acquire_ctx`, tracks a contended lock, debug stack depot handle, held-lock list, trylock-only mode, and interruptible mode.
- `struct drm_modeset_lock` wraps a `ww_mutex` and a list node used while held in an atomic update.
- APIs initialize/finalize acquire contexts, drop locks, back off after `-EDEADLK`, initialize/finalize locks, test/assert lock state, lock/unlock individual locks, lock/unlock all modeset locks, and warn when not all locks are held.
- `DRM_MODESET_LOCK_ALL_BEGIN()` and `DRM_MODESET_LOCK_ALL_END()` macro pair implement all-lock acquisition with retry labels and legacy `mode_config.mutex` handling.

## Control Flow
Callers create an acquire context, acquire one or more modeset locks, and if any lock returns `-EDEADLK`, call `drm_modeset_backoff()` to drop locks, slow-lock the contended lock, and retry. The all-lock macros wrap this pattern with labels and cleanup. Non-atomic drivers also take `dev->mode_config.mutex` around the all-lock sequence.

## Dependencies
The header includes Linux types, stack depot, and wound/wait mutex APIs. It forward-declares DRM device, CRTC, and plane types.

## Integration Points
Modeset locks protect connector routing, CRTC/plane state, atomic state acquisition, legacy modeset operations, and helper callbacks that may need additional object state. `drm_mode_config.connection_mutex` is a `drm_modeset_lock`.

## Risks
Every `-EDEADLK` must be handled by dropping/backing off and retrying; ignoring it can leave atomic updates unreliable. The BEGIN/END macros create labels, so control flow must be structured carefully and paired exactly. `trylock_only` is reserved for panic-style contexts. Finalizing a lock with a non-empty held list triggers a warning.

## Test/Build Signals
Tests should exercise normal multi-lock acquisition, forced `-EDEADLK` retry, interruptible acquisition, all-lock macro cleanup on success/failure, non-atomic legacy mutex behavior, lock assertions, and warning paths for improper finalization.
