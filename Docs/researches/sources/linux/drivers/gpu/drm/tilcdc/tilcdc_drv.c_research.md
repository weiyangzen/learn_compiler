# Research: sources/linux/drivers/gpu/drm/tilcdc/tilcdc_drv.c

## Purpose
Provides the platform DRM driver for TI LCDC: probe/remove/shutdown, DRM driver definition, mode config setup, IRQ wrapper, debugfs, runtime resources, format selection, limits from device tree, and PM sleep hooks.

## Important APIs/Data Structures
Defines `tilcdc_driver`, `tilcdc_platform_driver`, OF match table, format arrays for rev1/straight/crossed/legacy wiring, `tilcdc_atomic_check`, IRQ install/uninstall, optional cpufreq notifier, and debugfs register/MM dump entries.

## Control Flow
Probe allocates the DRM-private object, initializes mode config and workqueue, maps MMIO, gets functional clock, enables PM, detects LCDC revision from PID, selects formats and limits, creates CRTC, initializes mode config, registers cpufreq notifier, creates encoder/connector, initializes vblank, installs IRQ, resets mode config, starts polling, registers DRM, and sets up the client. Remove reverses registration, IRQ, notifier, PM, clock, and workqueue setup.

## Dependencies
Depends on platform, OF, pinctrl PM, PM runtime, DRM GEM DMA, fbdev DMA, debugfs, module, probe helper, vblank, and local encoder/register/CRTC APIs.

## Integration Points
Owns `struct tilcdc_drm_private` and coordinates CRTC, plane, encoder, and register helper code. Device tree properties configure bandwidth, width, pixel clock, and blue/red wiring.

## Risks
Probe cleanup must match partial initialization. Unknown PID defaults to revision 1, reducing format support. Format selection affects fbdev color mode. Missing connector triggers probe deferral.

## Test/Build Signals
Useful signals are successful PID read, selected format set, CRTC/encoder/connector creation, IRQ install, DRM registration, and debugfs register reads when enabled.
