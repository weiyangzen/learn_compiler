# Research: sources/linux/drivers/gpu/drm/msm/msm_kms.h

## Purpose
This header defines the common interface between MSM DRM core code and display-controller-specific KMS backends.

## Important APIs/Data Structures
The main contract is `struct msm_kms_funcs`, with hooks for hardware init, IRQs, vblank, atomic commit phases, pixel clock rounding, destroy, snapshots, and debugfs. Shared state lives in `struct msm_kms`, which stores backend device pointers, IRQ state, display VM, snapshot workers, async commit locks/timers, a workqueue, and per-CRTC event threads. Helper types include `struct msm_pending_timer` and `struct msm_drm_thread`.

## Control Flow
The inline `msm_kms_init()` initializes commit locks, stores the function table, creates an ordered workqueue, and initializes pending timers. `msm_kms_destroy()` tears down timers and the workqueue. Public prototypes expose KMS init, post-init, unregister, and uninit, with stub versions when `CONFIG_DRM_MSM_KMS` is disabled.

## Dependencies
It depends on DRM core types, Linux clocks/regulators, MSM driver definitions, and atomic pending timer helpers declared elsewhere in the MSM display stack.

## Integration Points
`msm_kms.c` consumes this header directly. Backend drivers for MDP/DPU implement `msm_kms_funcs` and embed/populate `struct msm_kms`. Atomic commit code relies on the commit hooks and CRTC mask iteration macros.

## Risks
The commit hook ordering is part of the backend contract and especially sensitive for async commits, where prepare/flush/complete calls may not be one-to-one. Workqueue or pending timer initialization failures must be unwound by callers. Stub functions return `-ENODEV` or no-op when KMS support is disabled.

## Test/Build Signals
Build signals include backend implementations matching every required hook. Runtime signals include correct pending timer behavior, ordered vblank work, snapshot support, and successful KMS init/uninit with all configured backends.
