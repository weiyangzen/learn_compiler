# Research: sources/linux/drivers/gpu/drm/i915/i915_gem_ww.h

## Purpose
This header defines the i915 GEM wound/wait locking context and retry-loop helper used for multi-object reservation locking.

## Important APIs/Data Structures
- `struct i915_gem_ww_ctx` wraps `ww_acquire_ctx`, a list of locked objects, the current contended object, and an interruptible flag.
- `i915_gem_ww_ctx_init()`, `i915_gem_ww_ctx_fini()`, `i915_gem_ww_ctx_backoff()`, and `i915_gem_ww_unlock_single()` are the public helpers.
- `__i915_gem_ww_fini()` is an inline internal loop helper.
- `for_i915_gem_ww(_ww, _err, _intr)` creates a retry loop that keeps running while the body reports `-EDEADLK`.

## Control Flow
The macro initializes the context and sets the loop error to `-EDEADLK`. Each loop body attempts work. The inline finalizer performs backoff when the body returns `-EDEADLK`, causing another loop iteration if backoff succeeded. Any non-deadlock result finalizes the context.

## Dependencies
It includes DRM driver definitions for ww acquire context support and forward relies on GEM object declarations from users of the API.

## Integration Points
GGTT pinning and GEM multi-object operations use `for_i915_gem_ww()` to express deadlock-safe locking loops compactly.

## Risks
The macro depends on the body assigning `_err` correctly. Returning success without all expected locks or forgetting to set `_err` from `IS_ERR()` paths can finalize too early. `__i915_gem_ww_fini()` is explicitly internal and should not be called directly by new code.

## Test/Build Signals
Compilation catches signature drift. Lockdep, eviction stress, and execbuf/pinning paths validate deadlock backoff behavior.
