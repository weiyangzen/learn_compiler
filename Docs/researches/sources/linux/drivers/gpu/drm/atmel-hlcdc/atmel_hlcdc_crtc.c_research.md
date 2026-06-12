# Research: sources/linux/drivers/gpu/drm/atmel-hlcdc/atmel_hlcdc_crtc.c

## Purpose
`atmel_hlcdc_crtc.c` implements the DRM CRTC for Atmel/Microchip HLCDC and XLCDC controllers: mode timing programming, output-format selection, power sequencing, vblank handling, page-flip completion, and CRTC state management.

## Important APIs/Data Structures
`struct atmel_hlcdc_crtc_state` extends `drm_crtc_state` with `output_mode` and XLCDC `dpi`. `struct atmel_hlcdc_crtc` wraps `drm_crtc`, tracks the controller, pending vblank event, and CRTC id. Public entry points are `atmel_hlcdc_crtc_irq()` and `atmel_hlcdc_crtc_create()`.

## Control Flow
`mode_set_nofb` derives porch/sync values from adjusted mode, computes pixel-clock divider, applies bus polarity and output mode, then updates HLCDC CFG registers. Atomic check chooses compatible RGB/DPI output mode, prepares discard area, and assigns AHB routing. Atomic enable/disable sequences runtime PM, pinctrl, clocks, and status polling. Atomic flush arms page-flip events; SOF IRQ completes them.

## Dependencies
The file depends on Linux clocks, pinctrl, runtime PM, media bus formats, videomode helpers, DRM atomic/vblank helpers, and `atmel_hlcdc_dc.h`.

## Integration Points
It consumes encoder bus formats from `atmel_hlcdc_encoder_get_bus_fmt()`, delegates mode validity to `atmel_hlcdc_dc_mode_valid()`, and coordinates plane preparation through plane helper APIs.

## Risks
Clock divider rounding directly affects display stability. Output format negotiation can fail if connector bus formats are incomplete. Missing primary layer setup would make `atmel_hlcdc_crtc_create()` dereference an absent primary plane.

## Test/Build Signals
Runtime signals include valid mode acceptance/rejection, stable pixel clock, vblank IRQ delivery, page-flip event completion, and correct RGB/DPI output on HLCDC and XLCDC variants.
