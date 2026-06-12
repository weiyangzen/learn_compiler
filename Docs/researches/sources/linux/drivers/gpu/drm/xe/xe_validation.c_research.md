# Research: sources/linux/drivers/gpu/drm/xe/xe_validation.c

## Purpose
`xe_validation.c` implements validation transactions that combine `drm_exec` locking with an Xe validation-domain rwsem for exhaustive eviction. It lets normal validators run concurrently in read mode, then retry allocation/locking failures in exclusive mode when OOM or debug contention injection suggests exhaustive eviction is needed.

## Important APIs/Data Structures
The central type is `struct xe_validation_ctx`, paired with `struct xe_validation_device`. Public functions are `xe_validation_ctx_init()`, `xe_validation_exec_lock()`, `xe_validation_ctx_fini()`, and `xe_validation_should_retry()`. In debug builds, `xe_validation_assert_exec()` validates sentinel `drm_exec` pointers such as unimplemented, unsupported, and KUnit opt-out cases.

## Control Flow
Context init records flags, tries or takes the validation lock in read/write mode, and initializes `drm_exec` with interruptible/ignore-duplicate flags. `xe_validation_exec_lock()` wraps `drm_gpuvm_exec_lock()` in the same validation-domain lock and retries after switching to exclusive mode when appropriate. Retry logic promotes non-exclusive transactions on `-ENOMEM`; with debug ww slowpath it can also retry exclusive transactions if contention was injected. Fini tears down `drm_exec` and unlocks the validation domain.

## Dependencies
The file depends on DRM exec, GEM, GPUVM exec locking, DMA reservation/ww mutex behavior, Xe assertions, and declarations in `xe_validation.h`. Debug behavior depends on `CONFIG_DRM_XE_DEBUG`, `CONFIG_DEBUG_WW_MUTEX_SLOWPATH`, and optional KUnit.

## Integration Points
BO/VM validation paths use this wrapper around `drm_exec_until_all_locked()` loops and GPUVM exec locking. The domain lock serializes validators only when escalation to exhaustive eviction is requested, reducing normal-path contention while providing a coordinated retry path.

## Risks
Retry decisions overload `-ENOMEM` to mean either real OOM or converted deadlock/contention from lower layers. The debug slowpath peeks at `drm_exec`/ww internals and is explicitly called out as temporary. Callers must call fini on initialized contexts and use `xe_validation_retry_on_oom()` only in the expected `drm_exec` retry loop shape.

## Test/Build Signals
Build signals include config-specific compilation of debug assertions and slowpath injection. Runtime signals include successful validation under normal concurrent allocation, exclusive retry after OOM, no leaked locks after failure, and lockdep coverage through validation lockdep helpers.
