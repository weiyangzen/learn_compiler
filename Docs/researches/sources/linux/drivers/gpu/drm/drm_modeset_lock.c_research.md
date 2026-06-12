# Research: sources/linux/drivers/gpu/drm/drm_modeset_lock.c

## Purpose

This file implements DRM's KMS modeset locking layer on top of `ww_mutex`. It provides deadlock-aware acquisition contexts for CRTC, plane, connection, and private-object locks, plus deprecated all-lock helpers for legacy callers and debugging support for missing backoff.

## Important APIs/Data Structures

- `struct drm_modeset_lock` wraps a `ww_mutex` and a list node used to track locks held by an acquire context.
- `struct drm_modeset_acquire_ctx` stores the `ww_acquire_ctx`, held-lock list, interruptible/trylock flags, contended lock pointer, and optional debug stack depot handle.
- Public APIs include `drm_modeset_lock_init()`, `drm_modeset_lock()`, `drm_modeset_unlock()`, `drm_modeset_lock_single_interruptible()`, `drm_modeset_acquire_init()`, `drm_modeset_acquire_fini()`, `drm_modeset_drop_locks()`, `drm_modeset_backoff()`, and `drm_modeset_lock_all_ctx()`.
- Deprecated compatibility APIs are `drm_modeset_lock_all()` and `drm_modeset_unlock_all()`, which stash a global acquire context in `dev->mode_config.acquire_ctx`.
- `crtc_ww_class` is the wound/wait class shared by all DRM modeset locks.

## Control Flow

- Acquire contexts are initialized by zeroing the context, initializing the `ww_acquire_ctx`, and setting up the held-lock list. The interruptible flag changes later lock waits to interruptible waits.
- `drm_modeset_lock()` either locks a single `ww_mutex` without tracking when no context is supplied, or routes through `modeset_lock()` to lock with the acquire context and add the lock to `ctx->locked`.
- If `ww_mutex` returns `-EALREADY`, the lock helper treats the already-held lock as success. If it returns `-EDEADLK`, the helper records the contended lock and optional debug stack.
- `drm_modeset_backoff()` clears the contended record, drops all locks held by the context, and takes the contended lock through the slow ww_mutex path so callers can retry acquisition in a safe order.
- `drm_modeset_drop_locks()` repeatedly unlocks the first tracked lock until the context list is empty.
- `drm_modeset_lock_all_ctx()` locks the global connection mutex, every CRTC mutex, every plane mutex, and every private object lock with the caller-provided acquire context.
- Deprecated `drm_modeset_lock_all()` additionally locks `mode_config.mutex`, allocates a context, retries all-lock acquisition on `-EDEADLK`, marks acquisition done, and stores the context for `drm_modeset_unlock_all()`.

## Dependencies

- Linux `ww_mutex` provides deadlock detection and backoff mechanics.
- DRM core iteration helpers enumerate CRTCs, planes, and private objects.
- Optional `CONFIG_DRM_DEBUG_MODESET_LOCK` uses stack trace and stack depot APIs to report callers that attempt more locking after a contended lock without backoff.
- DRM logging and printer APIs emit debug diagnostics.

## Integration Points

- Atomic modeset code uses acquire contexts to lock randomly ordered KMS objects selected by userspace without deadlocking.
- Generic ioctl helpers use `DRM_MODESET_LOCK_ALL_BEGIN()` and `DRM_MODESET_LOCK_ALL_END()` macros around this API for all-lock critical sections.
- `drm_mode_config` initialization creates the connection mutex with `drm_modeset_lock_init()`, and DRM objects initialize their own modeset locks similarly.
- Legacy callers can still use `drm_modeset_lock_all()` and `drm_modeset_unlock_all()`, but new code should pass contexts explicitly.

## Risks

- After `-EDEADLK`, callers must call `drm_modeset_backoff()` before taking more locks. The debug path warns when this rule is violated.
- The deprecated global all-lock API is brittle because it stores state in `mode_config.acquire_ctx` and cannot be safely nested.
- `drm_modeset_unlock()` assumes the lock is tracked on a list and unconditionally deletes its list node; misuse with mismatched lock/unlock calls can corrupt context tracking.
- `trylock_only` mode depends on the caller holding the ww acquire context according to lockdep.
- All-lock acquisition does not take `mode_config.mutex`; callers that need connector hotplug/probe list stability must lock that separately.

## Test/Build Signals

- Build coverage is visible through exported locking primitives and their use from modeset and atomic paths.
- Locking tests should cover single-lock NULL-context behavior, tracked context locking, already-held lock behavior, interruptible waits, and drop-all ordering.
- Deadlock tests should force `-EDEADLK`, verify `ctx->contended` is set, call `drm_modeset_backoff()`, and retry acquisition successfully.
- Deprecated all-lock tests should verify the global context is stored and cleared and that `mode_config.mutex` is held while expected.
- Debug builds with `CONFIG_DRM_DEBUG_MODESET_LOCK` should print stack information if code continues locking after a contended lock without backoff.
