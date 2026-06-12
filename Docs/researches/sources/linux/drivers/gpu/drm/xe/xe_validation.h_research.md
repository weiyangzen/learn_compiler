# Research: sources/linux/drivers/gpu/drm/xe/xe_validation.h

## Purpose
`xe_validation.h` declares the Xe validation transaction API, sentinel `drm_exec` values for incomplete/unsupported paths, validation-domain structures, retry helper macros, and cleanup-guard integration.

## Important APIs/Data Structures
Important definitions include `struct xe_validation_device` with an `rw_semaphore`, `struct xe_val_flags`, and `struct xe_validation_ctx`. Macros define `XE_VALIDATION_UNIMPLEMENTED`, `XE_VALIDATION_UNSUPPORTED`, `XE_VALIDATION_OPT_OUT`, `xe_validation_retry_on_oom()`, and `xe_validation_guard()`. APIs declared are `xe_validation_ctx_init()`, `xe_validation_exec_lock()`, `xe_validation_ctx_fini()`, `xe_validation_should_retry()`, and `xe_validation_device_init()`.

## Control Flow
Inline `xe_validation_lockdep()` creates and finalizes a dummy ww acquire context under `CONFIG_PROVE_LOCKING` to assert that `drm_exec` transactions are legal at sentinel-use sites. `xe_validation_retry_on_oom()` jumps to the internal drm_exec retry label if the context should retry. The guard class initializes validation, runs a scoped `drm_exec_until_all_locked()` loop, and automatically finalizes on scope exit.

## Dependencies
It depends on Linux DMA reservation types, rwsems, DRM exec/GEM/GPUVM forward declarations, and cleanup-class macros. Debug assertion implementation is conditional on `CONFIG_DRM_XE_DEBUG`.

## Integration Points
Validation callers use `xe_validation_device_init()` for each exhaustive-eviction domain, then wrap `drm_exec` locking with contexts or the guard macro. Sentinel exec pointers mark call paths that still lack full ww locking, are unsupported due to dma-buf constraints, or opt out in KUnit.

## Risks
Sentinel pointers are encoded as `ERR_PTR()` values and must never be passed to ordinary `drm_exec` operations. The retry macro depends on the local `drm_exec_until_all_locked()` implementation exposing `__drm_exec_retry_ptr`. Guard macro misuse outside that pattern can break control flow.

## Test/Build Signals
Compile-time signals include successful macro expansion under different debug/KUnit/prove-locking configs. Runtime signals include lockdep cleanliness, correct OOM retry behavior, and debug assertions catching invalid sentinel usage.
