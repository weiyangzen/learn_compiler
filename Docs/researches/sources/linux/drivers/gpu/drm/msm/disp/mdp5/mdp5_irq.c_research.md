# Research: sources/linux/drivers/gpu/drm/msm/disp/mdp5/mdp5_irq.c

## Purpose
`mdp5_irq.c` handles MDP5 interrupt mask programming, installation, top-level IRQ dispatch, underrun error reporting, and DRM vblank enable/disable.

## Important APIs/Data Structures
Public functions are `mdp5_set_irqmask()`, `mdp5_irq_preinstall()`, `mdp5_irq_postinstall()`, `mdp5_irq_uninstall()`, `mdp5_irq()`, `mdp5_enable_vblank()`, and `mdp5_disable_vblank()`. It uses `struct mdp_irq` via `mdp5_kms->error_handler` and the shared `mdp_kms` interrupt dispatch layer.

## Control Flow
`mdp5_set_irqmask()` clears newly enabled bits and writes the interrupt-enable register. Preinstall powers the device with runtime PM, clears all pending interrupts, disables all interrupt enables, and drops runtime PM. Postinstall registers a rate-limited underrun error handler for INTF0-3. The IRQ handler masks status by enabled bits, clears handled bits, dispatches registered callbacks, and calls DRM vblank handling for CRTCs whose vblank mask is set. Vblank enable/disable wraps shared mask updates in runtime PM get/put.

## Dependencies
It depends on Linux IRQ headers, DRM print/vblank helpers, `mdp5_kms.h`, generated MDP5 interrupt registers, runtime PM, and shared MDP IRQ helpers.

## Integration Points
MDP5 KMS installs these functions in its KMS ops. `mdp5_crtc.c` supplies per-CRTC vblank masks and registers CRTC vblank/error/PP_DONE callbacks with the shared IRQ layer.

## Risks
The top-level IRQ returns `IRQ_HANDLED` regardless of whether any enabled bit was present. Runtime PM get/put calls do not inspect return values. Error handler only registers interface underruns; other error sources require separate callbacks. Vblank mask drift can cause missed or extra DRM vblank events.

## Test/Build Signals
Runtime signals include clean IRQ pre/post install, no interrupt storms after uninstall, DRM vblank events for active CRTCs, PP_DONE callbacks for command mode through shared dispatch, and rate-limited underrun logs only on real hardware errors.
