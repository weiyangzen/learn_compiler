# Research: sources/linux/drivers/video/fbdev/core/fbcvt.c

## Purpose
`fbcvt.c` computes VESA Coordinated Video Timings for a requested framebuffer mode. It is used when mode strings request CVT generation rather than a table lookup.

## Important APIs and Data Structures
The exported API is `fb_find_mode_cvt(struct fb_videomode *mode, int margins, int rb)`. Internal state is collected in `struct fb_cvt_data`, which tracks requested geometry, refresh, margins, blanking, sync lengths, totals, pixel clock, aspect ratio, flags, and status. Helper functions compute horizontal period, ideal duty cycle, blanking, sync width, vertical blanking, total lines, pixel clock, aspect ratio, and conversion back to `struct fb_videomode`.

## Control Flow
`fb_find_mode_cvt()` initializes CVT state from the supplied `fb_videomode`, validates nonzero resolution and refresh, flags non-standard refresh/aspect choices, rounds horizontal resolution to the CVT cell size, doubles field refresh for interlaced modes, applies reduced-blanking and margin options, computes totals and porch sizes, prints the CVT name, converts timing results back into the mode, and returns zero on success or one for invalid input.

## Dependencies
The file depends on framebuffer mode definitions, `KHZ2PICOS()` conversion macros, integer math, kernel logging, and slab allocation for temporary CVT-name formatting.

## Integration Points
`modedb.c` calls `fb_find_mode_cvt()` when parsing mode strings containing the CVT `M` option, optionally with reduced blanking, interlace/progressive, and margin suffixes. The resulting `fb_videomode` is then validated through the target driver's `fb_check_var()` path.

## Risks
The algorithm uses integer arithmetic and rounding; small changes can affect pixel clocks and porch values. Reduced blanking is only advised at 60 Hz but still allowed with a status warning. Non-standard aspect ratios produce a timing but mark status. Input `mode->vmode` controls interlace behavior, and `mode->refresh` becomes field rate for interlaced output.

## Test and Build Signals
Build signals include successful compilation with `fb_find_mode_cvt()` exported through mode helpers. Runtime signals include parsing strings such as `1024x768M@60`, `1024x768MR@60`, and interlaced variants through `fb_find_mode()`, then accepting or rejecting the generated mode through driver `fb_check_var()`.
