# Research: sources/linux/drivers/gpu/drm/verisilicon/vs_crtc_regs.h

## Purpose
Defines Verisilicon DC display timing, sync, dither, gamma, and display IRQ register offsets and bitfields used by CRTC programming.

## Important APIs/Data Structures
Key macros include `VSDC_DISP_HSIZE/VSSIZE`, display/total field encoders, `VSDC_DISP_HSYNC/VSYNC`, sync start/end encoders, enable and polarity bits, plus dither/gamma/current-location and display IRQ offsets.

## Control Flow
No runtime control flow. `vs_crtc_mode_set_nofb()` composes mode timing values using these macros and writes them through regmap.

## Dependencies
Uses Linux bit macros. The layout is based on Verisilicon DC hardware definitions.

## Integration Points
Integrated with `vs_crtc.c`; the output index parameter must match `struct vs_crtc::id`.

## Risks
Register field width is 15 bits, making mode validation important. Incorrect polarity bit interpretation or field positioning can produce invalid video timing even when DRM mode validation succeeds.

## Test/Build Signals
Compile validates macro references. Runtime validation should compare actual output timings against requested DRM modes on both supported outputs.
