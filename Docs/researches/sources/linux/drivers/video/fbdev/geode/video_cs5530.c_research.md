# Research: sources/linux/drivers/video/fbdev/geode/video_cs5530.c

## Purpose
This file implements CS5530 video-output operations for the Geode GX1 framebuffer driver: dot-clock programming, display output configuration, and fbdev blanking.

## Important APIs/data structures
- `struct cs5530_pll_entry` and `cs5530_pll_table[]` map fbdev pixclock values in picoseconds to CS5530 PLL register values.
- `cs5530_set_dclk_frequency()` chooses the closest PLL entry and sequences reset/bypass writes to `CS5530_DOT_CLK_CONFIG`.
- `cs5530_configure_display()` programs CRT/panel power, data, sync enable, palette bypass, and sync polarity in `CS5530_DISPLAY_CONFIG`.
- `cs5530_blank_display()` maps fbdev blank modes to DAC, sync, and flat-panel power/data bits.
- `cs5530_vid_ops` exports these functions as `struct geode_vid_ops`.

## Control flow
The GX1 display-controller mode-set path calls `set_dclk` and `configure_display` via `par->vid_ops`. Clock setup scans the PLL table for minimum absolute pixclock difference, writes the selected PLL value, asserts reset/bypass, waits, then clears reset and bypass. Display configuration starts from the current display config, clears mode-dependent bits, applies defaults, enables CRT and/or flat panel based on `geodefb_par`, and writes final sync polarity. Blanking repeats the bit manipulation for each fbdev power state.

## Dependencies
The file depends on `geodefb.h` for `struct geodefb_par` and `struct geode_vid_ops`, and `video_cs5530.h` for CS5530 register offsets and bit definitions. It uses fbdev blank constants, MMIO `readl/writel`, and microsecond delays.

## Integration points
`gx1fb_core.c` assigns `par->vid_ops = &cs5530_vid_ops`. Panel dimensions and CRT enable flags are populated by GX1 core option parsing and directly influence which output bits are set.

## Risks
The PLL table is finite and nearest-match only, so arbitrary mode pixclocks may be approximated. There is no explicit lock-status polling after PLL programming, only a fixed delay. Flat-panel behavior only checks whether `panel_x > 0`, so malformed panel dimensions can affect output selection if accepted by the core parser.

## Test/build signals
Build requires `video_cs5530.h` and `geodefb.h` consistency. Runtime signals are correct dot clock for GX1 modes, visible CRT or panel output after probe, and expected behavior for `FB_BLANK_UNBLANK`, normal blank, sync suspend, and powerdown.
