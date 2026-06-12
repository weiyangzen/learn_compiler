# Research: sources/linux/drivers/gpu/drm/mxsfb/mxsfb_drv.c

## Purpose

This file is the platform DRM driver for older Freescale/NXP MXSFB/eLCDIF display controllers. It handles hardware variant selection, DRM device setup, platform resources, bridge/panel attachment, IRQ installation, vblank/CRC interrupt handling, power management, and module registration.

## Important APIs/Data Structures

- `enum mxsfb_devtype` selects V3, V4, or V6 hardware behavior.
- `mxsfb_devdata[]` supplies per-version register offsets, HSYNC width layout, overlay support, CTRL2 support, and CRC32 support.
- `mxsfb_driver` is the `struct drm_driver` for `mxsfb-drm`.
- `mxsfb_fb_create()` restricts framebuffer pitch to exactly `width * cpp`.
- `mxsfb_irq_handler()` handles frame-done IRQs and optional CRC capture.
- `mxsfb_attach_bridge()` converts a panel to a bridge when needed and stores connector/bridge pointers.

## Control Flow

Probe allocates a DRM device, calls `mxsfb_load()` with OF match data, removes conflicting early framebuffers, registers the DRM device, and starts client setup. `mxsfb_load()` allocates private state, maps MMIO, gets clocks, sets a 32-bit DMA mask, enables runtime PM, initializes mode config and KMS, initializes vblank, attaches the panel or bridge, installs IRQs with runtime PM active, starts polling, and stores driver data. IRQ handling reports vblank and, when CRC is active, reads `LCDC_V4_CRC_STAT` and submits a one-value CRC entry. Remove/shutdown use atomic shutdown and explicit unload.

## Dependencies

The file depends on platform, OF/property, aperture, clock, DMA, runtime PM, and IRQ APIs. DRM dependencies include atomic helpers, bridge/panel helpers, GEM DMA, fbdev DMA, vblank, polling, and mode config helpers. Local dependencies are `mxsfb_drv.h`, `mxsfb_regs.h`, and `mxsfb_kms_init()`.

## Integration Points

Device-tree compatible strings select hardware behavior. `drm_of_find_panel_or_bridge()` integrates display endpoints. CRC support integrates with DRM CRTC CRC APIs through KMS callbacks and the frame-done IRQ. Runtime PM and AXI clock helpers are used by both driver and KMS paths.

## Risks

The strict pitch check rejects framebuffers with padding, which is intentional but can surprise generic userspace. IRQ install uses unmanaged `request_irq()` paired with explicit uninstall, so unload ordering matters. `mxsfb_probe()` returns immediately on aperture removal failure after `mxsfb_load()`, so error unwinding should be watched carefully. Optional clocks and per-version register offsets require accurate OF match data.

## Test/Build Signals

Build signals include successful compilation for `fsl,imx23-lcdif`, `fsl,imx28-lcdif`, and `fsl,imx6sx-lcdif` matches. Runtime signals are bridge/panel attachment, page flips with frame-done vblank events, CRC source `"auto"` where supported, suspend/resume, and clean removal without IRQ or runtime PM warnings.
