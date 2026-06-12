# Research: sources/linux/drivers/video/fbdev/i810/i810_gtf.c

## Purpose

This file provides the i810 VESA GTF/custom timing implementation. It converts `fb_var_screeninfo` timing values into i810 VGA/extended VGA register fields and selects FIFO watermark values from pixel-clock tables.

## Important APIs/Data Structures

- `struct wm_info` stores a pixel frequency and corresponding hardware watermark.
- Six watermark tables cover 8, 16, and 24/32 bpp at 100 MHz and 133 MHz memory frequencies.
- `round_off_xres()` and `round_off_yres()` are no-ops in this implementation, leaving custom/GTF dimensions to the common validator.
- `i810fb_encode_registers()` computes CRTC fields, sync polarity, interlace/double-scan bits, and overlay active-region state.
- `i810_get_watermark()` finds the closest watermark table entry for the requested pixel clock.

## Control Flow

`i810fb_encode_registers()` reads visible resolution and margins from `var`, then encodes horizontal total, visible end, blanking, and sync into `par->regs.cr00` through `cr39`. It performs similar calculations for vertical total, visible end, blanking, sync, and extended high bits. It preserves the non-timing bits of `CR11` by reading current hardware state through `par->mmio_start_virtual`.

After register encoding, it sets `par->regs.msr` according to fbdev sync polarity flags, sets `par->interlace` or `cr09` for interlaced/doublescan modes, and computes `par->ovract`. `i810_get_watermark()` chooses the correct table for memory frequency and bpp, converts picoseconds to MHz-like units with `1000000 / var->pixclock`, and returns the watermark with the smallest absolute difference.

## Dependencies

The file includes kernel helpers plus `i810_regs.h`, `i810.h`, and `i810_main.h`. It depends on CRTC register constants such as `CR11` and fbdev mode flags such as `FB_SYNC_HOR_HIGH_ACT`, `FB_SYNC_VERT_HIGH_ACT`, `FB_VMODE_INTERLACED`, and `FB_VMODE_DOUBLE`.

## Integration Points

`i810_main.c` calls this file through the shared timing API declared in `i810_main.h`. It is selected when `CONFIG_FB_I810_GTF` makes `IS_DVT` false, allowing `i810_check_var()` to preserve non-DVT mode types and derive modelines through fbdev monitor validation.

## Risks

Timing arithmetic is hardware-specific and bit-packed. Off-by-one errors in blanking or sync calculations can produce unstable display output. The watermark table match is nearest-frequency rather than conservative ceiling-only selection, so unusual clocks may pick a value below the ideal safety margin. `i810fb_fill_var_timings()` is empty, so reverse timing normalization is not supplied by this implementation.

## Test/Build Signals

Build coverage requires the GTF configuration path. Runtime signals include successful custom/GTF mode setting, correct sync polarity behavior, stable output across supported bpp values, and absence of FIFO underrun or display corruption when pixel clocks fall between table entries.
