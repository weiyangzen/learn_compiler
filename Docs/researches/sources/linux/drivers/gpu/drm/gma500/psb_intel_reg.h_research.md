# Research: sources/linux/drivers/gpu/drm/gma500/psb_intel_reg.h

## Purpose

This header is the gma500 display register map for Intel Poulsbo/Oaktrail/Cedartrail style display blocks. It names memory-mapped display controller, GPIO/GMBUS, panel power, pipe, plane, cursor, SDVO, LVDS, HDMI/DP, MIPI DBI/DSI, and sideband/DPIO registers plus their bit fields so the driver can program display modes and panel links without hard-coded constants in implementation files.

## Important APIs/Data Structures

- GPIO and GMBUS definitions (`GPIOA` through `GPIOH`, `GMBUS0` through `GMBUS5`) describe bit-banged and hardware I2C/DDC controls used by connectors and SDVO paths.
- Panel and backlight definitions (`PP_STATUS`, `PP_CONTROL`, `BLC_PWM_CTL*`, `PFIT_CONTROL`) encode panel sequencing, PWM duty/frequency, and fitter/scaler controls.
- Pipe, plane, cursor, palette, and timing registers (`HTOTAL_*`, `PIPE*CONF`, `DSP*`, `CUR*`) provide the display mode programming vocabulary.
- Output registers and masks (`SDVOB`, `SDVOC`, `LVDS`, `DP_B`, `DP_C`, HDMI-related bits) are consumed by encoder drivers to enable links, select pipes, set pixel multipliers, and preserve reserved bits.
- Utility macros such as `PSB_MASK`, `SET_FIELD`, `GET_FIELD`, and `_PIPE` help construct field values and pipe-relative register addresses.

## Control Flow

This file has no executable control flow. Its definitions are pulled into mode-setting and connector code, which typically read a register, mask fields from this header, write the modified value back, and sometimes post the write with a read. Pipe-relative macros are used to select the correct register bank during CRTC setup or vblank accounting.

## Dependencies

The header depends only on C preprocessor semantics and Linux integer types supplied by including source files. It is paired with gma500 register access macros such as `REG_READ`, `REG_WRITE`, `PSB_RVDC32`, and sideband helpers defined outside this file. It is included by display implementation files such as SDVO and IRQ code.

## Integration Points

- `psb_intel_sdvo.c` uses SDVO port registers, GMBUS port constants, and DDC-related definitions.
- `psb_irq.c` uses pipe status, pipe config, frame counter, interrupt, and hotplug definitions from this display register layer.
- LVDS, DP, HDMI, backlight, and panel power code in the same driver family rely on the panel, pipe, and output bit definitions.

## Risks

- Register constants encode hardware contracts. A wrong offset or mask can silently program the wrong block or corrupt reserved bits.
- Several definitions cover multiple hardware generations with similar but not identical semantics, so using a Cedartrail-specific field on Poulsbo/Oaktrail or vice versa can break display bring-up.
- Bit-field helper macros assume conventional `_MASK` and `_SHIFT` names; mismatched field names produce incorrect values at compile time or runtime.
- Header-only register maps are hard to test directly; regressions usually appear as failed modesets, missing backlight, broken DDC, or interrupt failures.

## Test/Build Signals

- Build signal: all gma500 display files that include this header compile without unknown identifiers or type issues.
- Runtime signal: connectors enumerate, DDC reads succeed, panel power and backlight controls work, and modesets preserve stable display output.
- Debug signal: failed modesets, stuck pipe status bits, invalid vblank counters, or missing hotplug events point back to incorrect use of these definitions.
