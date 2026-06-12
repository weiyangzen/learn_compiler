# Research: sources/linux/drivers/gpu/drm/renesas/shmobile/shmob_drm_drv.c

## Purpose
This file is the SH-Mobile DRM platform driver. It sets up clocks, DRM device state, MMIO, vblank IRQ handling, runtime/system PM, KMS initialization, and DRM device registration.

## Important APIs and Data Structures
Key elements include `shmob_drm_setup_clocks()`, IRQ handler `shmob_drm_irq()`, DRM driver `shmob_drm_driver`, PM callbacks, platform probe/remove/shutdown, and OF config `shmob_arm_config`. The driver uses `DEFINE_DRM_GEM_DMA_FOPS()` and DMA GEM/fbdev helper ops.

## Control Flow
Probe obtains OF match data or legacy platform data, allocates a managed DRM device, initializes config and IRQ lock, maps MMIO, selects the dot-clock source, enables runtime PM, initializes vblank, initializes KMS, requests IRQ, registers DRM, and starts DRM clients with RGB565. The IRQ handler acknowledges `LDINTR`, calls DRM vblank handling, and completes page flips on vertical sync. Runtime PM enables/disables the selected clock; system PM suspends/resumes mode config.

## Dependencies
It depends on platform and OF APIs, clocks, runtime PM, DRM core, GEM DMA helpers, local KMS/CRTC/plane/register support, and platform data definitions.

## Integration Points
KMS initialization creates CRTC, encoder, connector, and planes. The IRQ path integrates with CRTC page-flip state. Runtime PM is entered by CRTC enable/disable paths.

## Risks
The driver supports both OF config and platform data, and fails probe if neither is present. `LDINTR` combines status and enable bits, so IRQ acknowledgement uses a spinlock and XOR masking. Clock-source selection maps platform config to specific LCDC clock selector bits.

## Test and Build Signals
Signals include probe on `renesas,r8a7740-lcdc` or `renesas,sh73a0-lcdc`, successful IRQ request, vblank events, page-flip completion, runtime PM clock toggling, and clean DRM unregister/shutdown.
