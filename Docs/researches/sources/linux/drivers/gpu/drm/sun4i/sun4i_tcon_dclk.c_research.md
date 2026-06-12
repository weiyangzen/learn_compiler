# Research: sources/linux/drivers/gpu/drm/sun4i/sun4i_tcon_dclk.c

## Purpose
This file implements the TCON channel 0 dot clock as a Linux common-clock provider. It gates, divides, rounds, and phase-adjusts the pixel clock used by RGB, LVDS, and DSI TCON0 modes.

## Important APIs/Data Structures
- `struct sun4i_dclk` wraps `clk_hw`, regmap, and TCON state.
- `sun4i_dclk_create()` registers the clock named by `clock-output-names`.
- `sun4i_dclk_free()` unregisters it.
- Clock ops implement enable/disable/is_enabled, recalc/determine/set rate, and get/set phase.
- Divider search respects `tcon->dclk_min_div` and `tcon->dclk_max_div`.

## Control Flow
TCON bind creates the DCLK after TCON clocks and regmap are initialized. Mode validation and mode-set paths adjust the min/max divider range for the output type, then use the clock framework to set or round rates. Enabling toggles the DCLK gate bit; setting phase updates the IO polarity phase bits.

## Dependencies
The code depends on Linux `clk-provider`, regmap, and TCON register definitions from `sun4i_tcon.h`.

## Integration Points
`sun4i_tcon.c` creates/frees the DCLK and sets its rate for RGB, LVDS, and DSI CPU-interface modes. `sun4i_rgb.c` uses `clk_round_rate(tcon->dclk, ...)` for bridge mode validation.

## Risks
Divider selection depends on mutable TCON min/max fields set by callers. `sun4i_dclk_set_rate()` writes `parent_rate / rate` without explicit bounds checking after clock framework negotiation. Phase is quantized to 120-degree steps.

## Test/Build Signals
Build signal is successful clock registration and exported symbol resolution. Runtime signals include expected clock rate in debugfs, valid mode rounding, correct DCLK gate state during output enable/disable, and phase writes reflected in IO polarity registers.
