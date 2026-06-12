# Research: sources/linux/drivers/gpu/drm/sun4i/sun4i_hdmi_tmds_clk.c

## Purpose
This file registers the legacy HDMI TMDS clock as a Linux common-clock provider backed by HDMI PLL and pad control registers. It lets DRM mode validation and enable paths round and program TMDS rates through the clock framework.

## Important APIs/Data Structures
- `struct sun4i_tmds` wraps `clk_hw`, a pointer to `struct sun4i_hdmi`, and the variant divider offset.
- `sun4i_tmds_create()` registers the `hdmi-tmds` clock with PLL0/PLL1 parents.
- `sun4i_tmds_determine_rate()` searches parent rates, half-clock settings, and dividers.
- `sun4i_tmds_set_rate()` writes the halve-clock bit and PLL divider field.
- `sun4i_tmds_get_parent()` and `sun4i_tmds_set_parent()` read/write the parent select field in `PLL_DBG0`.

## Control Flow
During HDMI bind, the driver creates the TMDS clock after obtaining PLL parents and regmap access. Clock consumers call determine/round during mode validation and set-rate during HDMI enable. The clock ops choose the best parent and divider combination, then update pad and PLL control registers.

## Dependencies
The file depends on Linux `clk-provider`, MMIO access, and HDMI register/variant definitions from `sun4i_hdmi.h`.

## Integration Points
`sun4i_hdmi_enc.c` creates this clock, validates mode clocks with `clk_round_rate()`, and sets `mod_clk`/`tmds_clk` to the HDMI TMDS character rate during atomic enable.

## Risks
Divider calculation only considers integer dividers and an optional half divider, so some pixel clocks may fail HDMI tolerance. The code must preserve pad control bits also touched by the HDMI enable path. Parent index handling only accepts two parents.

## Test/Build Signals
Build signal is successful clock-provider registration. Runtime signals include mode validation returning `MODE_OK` for common CEA modes, correct parent selection in clock debugfs, and a programmed TMDS rate matching the requested HDMI character rate.
