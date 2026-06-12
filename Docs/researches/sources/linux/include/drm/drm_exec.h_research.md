# Research: sources/linux/include/drm/drm_exec.h

## Purpose
`drm_exec.h` defines a helper context for locking multiple GEM objects with ww-mutex semantics. It gives drivers a contention-aware loop for preparing all BO reservations before submission or validation.

## Important APIs/Data Structures
`DRM_EXEC_INTERRUPTIBLE_WAIT` and `DRM_EXEC_IGNORE_DUPLICATES` configure behavior. `struct drm_exec` stores flags, ww acquire ticket, locked-object count/capacity, object array, contended object, and prelocked object. Helpers include `drm_exec_obj()`, forward and reverse locked-object iterators, `drm_exec_until_all_locked()`, `drm_exec_retry_on_contention()`, `drm_exec_is_contended()`, `drm_exec_init()`, `drm_exec_fini()`, `drm_exec_cleanup()`, `drm_exec_lock_obj()`, `drm_exec_unlock_obj()`, `drm_exec_prepare_obj()`, and `drm_exec_prepare_array()`.

## Control Flow
Callers initialize `drm_exec`, enter `drm_exec_until_all_locked()`, attempt to prepare or lock each object, and call `drm_exec_retry_on_contention()` after operations that may back off. On contention, cleanup releases partial locks and restarts the loop. After all objects are locked, the caller performs protected work and finally calls `drm_exec_fini()`.

## Dependencies
It includes `linux/compiler.h` and `linux/ww_mutex.h`, and forward-declares `struct drm_gem_object`.

## Integration Points
It integrates with GEM reservation locking, command submission, eviction, VM binding, and any path that must atomically prepare several buffer objects while avoiding deadlocks.

## Risks
The control-flow macros use a local goto pointer; retry must be used only inside the loop body. Missing cleanup/fini can leak locks or object arrays. Reverse iteration can wrap the unsigned index intentionally and relies on `drm_exec_obj()` returning NULL out of range.

## Test/Build Signals
Tests should cover duplicate objects, contention/retry, interruptible waits, reverse unlock ordering, array growth, and error unwinding. Build checks macro use and ww mutex dependency availability.
