# Research: sources/linux/drivers/video/fbdev/geode/video_gx.c

## Purpose
This file implements AMD Geode GX video-processor operations for dot-clock programming, CRT/TFT output configuration, and fbdev blanking.

## Important APIs/data structures
- `struct gx_pll_entry` plus `gx_pll_table_48MHz[]` and `gx_pll_table_14MHz[]` map pixclocks to `MSR_GLCP_DOTPLL` values and `MSR_GLCP_SYS_RSTPLL` divider bits.
- `gx_set_dclk_frequency()` selects the correct table by CPU stepping, picks the nearest pixclock, programs dot PLL/dividers, and waits for lock.
- `gx_configure_tft()` programs pad select, FP timing/polarity/dither, and panel power for TFT output.
- `gx_configure_display()` configures CRT sync, DAC power, gamma/palette behavior, display enable, and optionally TFT setup.
- `gx_blank_display()` maps fbdev blank modes to VP sync/DAC/CRT bits and flat-panel power.

## Control flow
The mode path calls `gx_set_dclk_frequency()` and `gx_configure_display()` from display-controller code. Clock setting computes a best PLL entry, updates DOTPLL with reset set, updates SYS_RSTPLL dividers, clears reset, and polls lock. Display configuration temporarily disables sync, clears old polarity/skew bits, applies defaults, powers CRT DACs up or down depending on `enable_crt`, writes VP display config, and calls TFT setup for flat-panel-only operation. Blanking adjusts sync/DAC/CRT enable bits and powers the FP on or off for powerdown.

## Dependencies
The implementation depends on `gxfb.h`, fbdev sync/blank constants, x86 CPU stepping data, x86 MSR access, CS5535 MSR identifiers, MMIO accessors, and delay helpers.

## Integration points
`gxfb_core.c` indirectly uses these functions via direct calls from the GX display mode-setting path and through `gxfb_blank()`. The flat-panel-vs-CRT decision comes from `par->enable_crt`, which core probe derives from `MSR_GX_GLD_MSR_CONFIG`.

## Risks
PLL programming is table-based and nearest-match. CPU stepping controls reference-clock selection, so wrong stepping detection can misprogram clocks. The file contains a suspicious `PREDIV2` definition inherited from `gxfb.h` usage context. Flat-panel setup manipulates undocumented pad-select and FP bits, making changes hardware-sensitive.

## Test/build signals
Runtime signals include a stable dot clock for supported VESA modes, correct CRT or TFT output selection, expected sync polarity, panel power behavior, and blank/unblank behavior across all fbdev blank states.
