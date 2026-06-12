# Research: sources/linux/drivers/video/fbdev/i810/i810_dvt.c

## Purpose

This file provides the i810 "discrete video timings" implementation. Instead of deriving VGA register values from arbitrary modelines, it selects from a static table of known modes and exposes helpers used by the common i810 framebuffer driver.

## Important APIs/Data Structures

- `std_modes[]` is the central data table. Each entry is a `struct mode_registers` initializer containing pixel clock, PLL fields, CRTC register bytes, watermark values for 8/16/24 bpp at 100 MHz and 133 MHz memory, and sync flags.
- `round_off_xres()` clamps requested widths to supported buckets: 640, 800, 1024, 1152, 1280, or 1600.
- `round_off_yres()` derives 4:3 height from the rounded width.
- `i810fb_encode_registers()` copies the selected table entry into `par->regs`.
- `i810fb_fill_var_timings()` reconstructs `fb_var_screeninfo` timing fields from the table.
- `i810_get_watermark()` selects a table watermark for the chosen memory frequency and bpp.

## Control Flow

Mode selection starts in `i810fb_find_best_mode()`. It matches table entries by horizontal display end (`cr01 == (xres >> 3) - 1`) and chooses the mode whose stored pixel clock is closest below or nearest to the requested pixel clock.

`i810fb_encode_registers()` uses that index, copies all hardware timing and watermark fields into `par->regs`, and computes `par->ovract` from visible width and horizontal margins. `i810fb_fill_var_timings()` performs the reverse mapping for fbdev state, deriving total pixels, margins, sync lengths, and sync polarity from CRTC/MSR bits. Watermark lookup is direct: the selected mode entry already carries watermarks for both supported memory clocks.

## Dependencies

The file depends on `i810_regs.h`, `i810.h`, and `i810_main.h` for register structure definitions, i810 private constants, and shared prototypes. It uses `ARRAY_SIZE` from kernel helpers through included headers.

## Integration Points

`i810_main.c` calls these helpers through prototypes in `i810_main.h`. The build-time `CONFIG_FB_I810_GTF` switch in `i810_main.h` determines whether this DVT implementation or the GTF implementation supplies the same public symbols.

## Risks

The table is authoritative; any wrong byte propagates directly into hardware register programming. `i810fb_find_best_mode()` primarily keys on width-derived `cr01`, so different refresh rates for the same width are distinguished only by pixel-clock proximity. `round_off_yres()` forces 4:3 modes and does not preserve user-requested aspect ratios.

## Test/Build Signals

Build success requires the DVT object to be selected instead of the GTF object. Runtime signals include stable modes at the listed resolutions/refresh rates, valid `fbset` timing output after mode selection, and no invalid-mode failures from `i810_check_params()` when requesting supported DVT modes.
