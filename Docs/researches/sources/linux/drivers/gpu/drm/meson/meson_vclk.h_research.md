# Research: sources/linux/drivers/gpu/drm/meson/meson_vclk.h

## Purpose

This header declares the Meson video-clock API used by display encoders to validate and program CVBS, HDMI VIC, and HDMI DMT clock paths.

## Important APIs/Data Structures

- Target IDs: `MESON_VCLK_TARGET_CVBS`, `MESON_VCLK_TARGET_HDMI`, and `MESON_VCLK_TARGET_DMT`.
- `MESON_VCLK_CVBS` defines the 27 MHz composite pixel clock.
- `meson_vclk_dmt_supported_freq()` validates a DMT pixel clock against PLL and SoC/package limits.
- `meson_vclk_vic_supported_freq()` validates HDMI CEA/VIC PHY and VCLK frequencies.
- `meson_vclk_setup()` programs the selected clock path, taking PHY, VCLK, VENC, DAC/HDMI pixel frequencies, and ENCI selection.

## Control Flow

Encoder mode validation calls the supported-frequency helpers before accepting a mode. Atomic enable paths call `meson_vclk_setup()` after VENC mode selection and before enabling video output. The target argument selects CVBS fixed VCLK2, HDMI table-driven VCLK, or DMT generic PLL setup.

## Dependencies

The header includes `<drm/drm_modes.h>` for `enum drm_mode_status` and forward-declares `struct meson_drm`. The implementation depends on HHI regmap access and SoC compatibility details.

## Integration Points

`meson_encoder_hdmi.c` uses both validation helpers and HDMI/DMT setup. `meson_encoder_cvbs.c` uses `MESON_VCLK_CVBS` and CVBS setup. Correct clock values must align with VENC mode setup and HDMI PHY programming.

## Risks

The public API accepts raw frequency arguments, so callers must already apply HDMI-specific rules such as YUV420 half pixel clock, VENC repeat, and ENCI/ENCP routing. A mismatch between validation inputs and setup inputs can accept a mode that later fails to program correctly.

## Test/Build Signals

Compile-time signals are available prototypes and DRM mode status type visibility. Runtime signals include successful mode validation and stable output clocks for CVBS, HDMI CEA modes, YUV420 modes, and DMT modes.
