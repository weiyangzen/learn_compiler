# Research: sources/linux/drivers/gpu/drm/msm/disp/mdp4/mdp4_irq.c

## Purpose
`mdp4_irq.c` owns MDP4 interrupt mask programming, install/uninstall hooks, top-level IRQ dispatch, underrun error handling, and CRTC vblank enable/disable operations.

## Important APIs/Data Structures
Public functions are `mdp4_set_irqmask()`, `mdp4_irq_preinstall()`, `mdp4_irq_postinstall()`, `mdp4_irq_uninstall()`, `mdp4_irq()`, `mdp4_enable_vblank()`, and `mdp4_disable_vblank()`. The file uses `struct mdp_irq` for the shared MDP IRQ dispatch framework and `mdp4_kms->error_handler` for underrun errors.

## Control Flow
Preinstall temporarily enables clocks, clears all pending interrupts, disables all interrupt enables, and disables clocks. Postinstall initializes the error handler for primary and external interface underruns and registers it. The IRQ handler reads enabled bits, masks status with enable, clears handled bits, dispatches registered MDP IRQ callbacks, then walks CRTCs and calls `drm_crtc_handle_vblank()` for matching CRTC vblank masks. Vblank enable/disable updates the shared vblank mask with clocks enabled.

## Dependencies
It depends on `mdp4_kms.h`, `msm_drv.h`, DRM print/vblank helpers, and shared MDP IRQ helpers such as `mdp_irq_register()`, `mdp_dispatch_irqs()`, and `mdp_update_vblank_mask()`.

## Integration Points
`mdp4_kms.c` installs these callbacks in `kms_funcs`. `mdp4_crtc.c` provides vblank masks through `mdp4_crtc_vblank()` and registers per-CRTC vblank/error callbacks with the shared MDP IRQ layer.

## Risks
The handler always returns `IRQ_HANDLED`, even when no enabled status bits were set. Error dumping depends on external `dumpstate` and is rate-limited. Vblank mask updates require clocks to be enabled; mismatched enable/disable calls could leave stale IRQ mask bits.

## Test/Build Signals
Runtime signals include clean IRQ install, vblank events reaching DRM for both CRTC paths, underrun logs only when hardware reports errors, and no interrupt storms after uninstall. Build validation covers register names `REG_MDP4_INTR_*`.
