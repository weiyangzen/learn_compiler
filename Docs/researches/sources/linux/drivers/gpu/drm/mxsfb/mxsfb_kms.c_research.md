# Research: sources/linux/drivers/gpu/drm/mxsfb/mxsfb_kms.c

## Purpose

This file implements the DRM KMS objects and atomic callbacks for older MXSFB/eLCDIF controllers. It programs display timings, framebuffer addresses, pixel and bus formats, controller reset/enable state, optional overlay plane state, vblank IRQ control, and optional CRC support.

## Important APIs/Data Structures

- `mxsfb_set_formats()`, `mxsfb_set_mode()`, `mxsfb_reset_block()`, `mxsfb_enable_controller()`, and `mxsfb_disable_controller()` are core register-programming helpers.
- `mxsfb_crtc_funcs` and `mxsfb_crtc_with_crc_funcs` expose standard and CRC-capable CRTC operations.
- `mxsfb_plane_primary_atomic_update()` updates the scanout buffer; `mxsfb_plane_overlay_atomic_update()` programs the AS overlay plane on supported hardware.
- `mxsfb_primary_plane_formats`, `mxsfb_overlay_plane_formats`, and `mxsfb_modifiers` define supported framebuffer layouts.
- `mxsfb_kms_init()` creates planes, CRTC, and the single encoder.

## Control Flow

Atomic enable gets runtime PM and AXI clock, enables vblank, resolves a bus format from the bridge or connector, resets the controller, programs format/timing/clock, writes current and next framebuffer addresses, and starts the controller. Atomic flush sends or arms pending vblank events. Primary plane updates write the next-buffer register for flips. Overlay updates program the AS buffer and format/alpha control, with a 64-byte offset workaround for unexplained hardware behavior. Atomic disable stops the controller, sends pending events, turns vblank off, disables AXI, and drops runtime PM.

## Dependencies

This file depends on DRM atomic, bridge, CRTC, encoder, framebuffer DMA, GEM DMA, plane, fourcc, vblank, media bus format, runtime PM, clocks, MMIO, and polling helpers. It relies on `mxsfb_devdata` from `mxsfb_drv.h` and register definitions from `mxsfb_regs.h`.

## Integration Points

Bridge input bus configuration and connector display info determine output bus format and flags. The IRQ handler in `mxsfb_drv.c` completes vblank and CRC events enabled here. CRC callbacks expose the `"auto"` source to DRM test tooling when the hardware has CRC32 support.

## Risks

Reset and FIFO clearing are required before mode programming; skipping them can produce shifted or corrupt output. Only linear modifiers are accepted. The overlay plane has a documented 64-byte DMA offset workaround that may affect visible pixels. Bus format fallback to RGB888 hides missing bridge support but may be wrong for some panels. Clock and PM ordering is critical around MMIO access.

## Test/Build Signals

Build signals include compiling with DRM atomic helpers and optional CRC callbacks. Runtime tests should cover RGB565 and XRGB8888 primary modes, overlay formats on V6 hardware, bridge and direct connector bus formats, page flips, CRC capture, suspend/resume, and controller disable under active scanout.
