# Research: sources/linux/drivers/gpu/drm/atmel-hlcdc/atmel_hlcdc_dc.c

## Purpose
`atmel_hlcdc_dc.c` is the main DRM platform driver for Atmel/Microchip HLCDC/XLCDC display controllers. It describes SoC layer capabilities, validates modes, installs IRQ handling, initializes DRM modeset objects, and handles probe/remove/shutdown.

## Important APIs/Data Structures
The file defines many `struct atmel_hlcdc_layer_desc` arrays and `struct atmel_hlcdc_dc_desc` instances for AT91SAM9, SAMA5, SAM9X60, SAM9X75, and SAMA7D65 variants. It exposes `atmel_hlcdc_dc_mode_valid()` and owns the `drm_driver`, OF match table, platform driver, and IRQ install/uninstall helpers.

## Control Flow
Probe allocates `struct atmel_hlcdc_dc`, loads SoC descriptor data from the parent MFD node, enables peripheral clock and runtime PM, initializes vblank and modeset objects, installs IRQs, registers DRM, and sets up the client. IRQ handling masks ISR with IMR, dispatches SOF to the CRTC, and routes layer status bits to plane IRQ handlers.

## Dependencies
It depends on Linux platform, module, clocks, IRQ, MFD HLCDC, runtime PM, and DRM GEM DMA/fbdev/modeset helpers.

## Integration Points
It calls `atmel_hlcdc_create_planes()`, `atmel_hlcdc_crtc_create()`, and `atmel_hlcdc_create_outputs()`. OF compatible strings select the layer layout and operations table used by the plane and CRTC code.

## Risks
SoC descriptor errors can misprogram layer offsets or capabilities. Probe assumes a valid MFD parent with regmap, IRQ, and clocks. IRQ status routing depends on layer IDs matching hardware status bit positions.

## Test/Build Signals
Signals include successful platform probe for each compatible string, clean DRM registration/unregistration, IRQ handling without spurious storms, and mode validation respecting per-SoC porch/sync limits.
