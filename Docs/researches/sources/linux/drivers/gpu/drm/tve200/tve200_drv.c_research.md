# Research: sources/linux/drivers/gpu/drm/tve200/tve200_drv.c

## Purpose
Implements TVE200 platform-driver probing, DRM device setup, mode configuration, bridge/panel discovery, IRQ registration, and remove/shutdown handling.

## Important APIs and Data Structures
Key routines are `tve200_modeset_init()`, `tve200_probe()`, `tve200_remove()`, and `tve200_shutdown()`. It defines `mode_config_funcs`, `tve200_drm_driver`, OF match data, and the `platform_driver`. It uses `tve200_drm_dev_private` to bind platform resources to DRM state.

## Control Flow
Probe allocates a DRM device with private storage, maps MMIO, acquires the clock and IRQ, initializes mode config, discovers an attached panel or bridge through OF graph helpers, initializes the display pipe, requests the IRQ, registers vblank support, resets mode config, registers the DRM device, and sets up generic clients. Remove unregisters and shuts down helpers; shutdown performs atomic shutdown.

## Dependencies
Depends on Linux platform, OF, MMIO, clocks, IRQ, module support, DRM driver/core, bridge/panel helpers, GEM DMA helpers, fbdev DMA, probe helpers, vblank, and atomic helpers.

## Integration Points
Calls `tve200_display_init()` and `tve200_irq()` from `tve200_display.c`. Builds under `DRM_TVE200` from the local Makefile and Kconfig.

## Risks
Probe has many resource-acquisition stages where ordering matters. OF graph or bridge/panel absence prevents display creation. IRQ registration depends on `dev_private` being fully initialized.

## Test and Build Signals
Signals include successful platform probe on matching `faraday,tve200`, DRM device registration, client setup, correct cleanup on probe failure/remove, and modeset/vblank operation through the display file.
