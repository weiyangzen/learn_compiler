# Research: sources/linux/drivers/gpu/drm/mxsfb/lcdif_kms.c

## Purpose

This file implements the atomic KMS pipeline for LCDIFv3. It programs framebuffer format, media bus format, color-space conversion, display timings, DMA descriptors, vblank enablement, and the primary plane/CRTC objects used by the platform driver.

## Important APIs/Data Structures

- `struct lcdif_crtc_state` extends `drm_crtc_state` with selected `bus_format` and `bus_flags`.
- `lcdif_yuv2rgb_coeffs` holds fixed-point CSC coefficients for BT.601, BT.709, and BT.2020 in limited and full range.
- `lcdif_set_formats()`, `lcdif_set_mode()`, `lcdif_enable_controller()`, and `lcdif_disable_controller()` are the central register programming helpers.
- `lcdif_crtc_funcs`, `lcdif_crtc_helper_funcs`, `lcdif_plane_funcs`, and `lcdif_plane_primary_helper_funcs` expose DRM atomic callbacks.
- `lcdif_kms_init()` registers the primary plane, color properties, and CRTC.

## Control Flow

Atomic check requires an active primary plane and resolves a consistent input bus format/flags from all connected bridge chains, defaulting to RGB888 when a bridge omits input formats. Atomic enable sets the pixel clock, gets runtime PM, resets the controller, programs formats and timings, writes the initial framebuffer DMA address, enables FIFO panic priority boosting, enables display output, and turns vblank on. Plane updates write low and high DMA address registers. Atomic flush triggers descriptor shadow load and arms or sends any pending vblank event. Atomic disable turns vblank off, disables descriptor/display output, sends pending disable events, and drops runtime PM.

## Dependencies

This file depends on DRM atomic, CRTC, plane, bridge, color management, framebuffer DMA, GEM DMA, fourcc, vblank, and media bus format APIs. It uses Linux clock, MMIO, polling, bitfield, runtime PM, and spinlock helpers. Local dependencies are `lcdif_drv.h` and `lcdif_regs.h`.

## Integration Points

It consumes bridge input bus configuration produced by external bridge drivers. DRM color encoding/range plane properties feed CSC programming for packed YUV formats. `lcdif_drv.c` calls `lcdif_kms_init()` and routes IRQ vblank completion back to the CRTC configured here.

## Risks

The bus-format consistency check can reject multi-output states if bridge drivers disagree or fail to expose formats. CSC programming depends on DRM color properties and packed YUV format mapping; mistakes can produce wrong colors rather than clean failures. Shadow-load and vblank event ordering is fragile because events are armed before the IRQ handler observes the shadow-load bit clear. The high DMA address field supports only the defined hardware mask, so address width assumptions must match the 36-bit DMA mask in the platform driver.

## Test/Build Signals

Build signals include successful compilation with DRM atomic helpers and media bus formats. Runtime tests should cover RGB and packed YUV framebuffers, RGB and UYVY bus outputs, page flips with vblank events, runtime suspend/resume, and bridge drivers with explicit and missing `atomic_get_input_bus_fmts` support.
