# Research: sources/linux/drivers/gpu/drm/i915/display/intel_lvds_regs.h

## Purpose
Defines LVDS and PCH LVDS port control registers and bitfields.

## Important APIs and Data Structures
Defines `LVDS`, `PCH_LVDS`, `LVDS_PORT_EN`, pipe select masks/prep helpers, dither, sync polarity, border enable, A-channel/B-channel power masks, A3 power, CLKB power, B0-B3 power, and `LVDS_DETECTED`.

## Control Flow
`intel_lvds.c` reads these fields during state readout and initialization, then writes them during pre-enable/enable/disable to select pipe, power channels, set polarity, and preserve BIOS bit-depth state.

## Dependencies
Depends on `intel_display_reg_defs.h` for MMIO and bitfield helper macros.

## Integration Points
Used only by LVDS support and any state readout that needs LVDS register decode.

## Risks
Pipe select bit widths differ between pre-CPT and CPT/PCH paths, so callers must choose the right mask. Channel power bits must match DPLL dual-channel settings.

## Test and Build Signals
Compile LVDS code and verify register dumps on GMCH and PCH-split LVDS systems.
