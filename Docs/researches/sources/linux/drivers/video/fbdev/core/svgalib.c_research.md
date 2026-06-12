# Research: sources/linux/drivers/video/fbdev/core/svgalib.c

## Purpose
`svgalib.c` provides shared helper routines for VGA/SVGA framebuffer drivers. It covers split-register writes, default VGA register programming, text/tile blitting helpers, tile cursor setup, blit capability reporting, PLL calculation, timing validation/programming, and framebuffer format matching.

## Important APIs and Data Structures
Exported APIs include `svga_wcrt_multi()`, `svga_wseq_multi()`, default register setters, `svga_set_textmode_vga_regs()`, tile helpers (`svga_settile()`, `svga_tilecopy()`, `svga_tilefill()`, `svga_tileblit()`, `svga_tilecursor()`, `svga_get_tilemax()`), `svga_get_caps()`, `svga_compute_pll()`, `svga_check_timings()`, `svga_set_timings()`, and `svga_match_format()`. Important input structures include `struct vga_regset`, `struct svga_pll`, `struct svga_timing_regs`, `struct svga_fb_format`, and fbdev tile structs.

## Control Flow
Register helpers iterate bitfield register descriptions and write spread values into CRT or sequencer registers. Default setters program standard VGA graphics, attribute, sequencer, CRTC, and text-mode state. Tile helpers write font data or character/attribute pairs into text memory and compute overlapping copy direction. PLL computation searches valid M/N/R settings close to the requested frequency within VCO limits. Timing checks round horizontal values to character granularity and ensure computed register values fit each register set. Timing programming writes the computed values and sync polarity. Format matching chooses the first compatible format or a bpp fallback.

## Dependencies
The file depends on low-level VGA I/O helpers from `<linux/svga.h>`, fbdev tile and mode structures, bitmap capability helpers, math helpers, MMIO accessors, and module/export infrastructure.

## Integration Points
SVGA framebuffer drivers use these helpers in mode validation, mode programming, text/tile accelerated console support, and format negotiation. fbcon tileblitting can call into driver tileops implemented with these routines.

## Risks
These routines program hardware registers directly, so incorrect register-set metadata can produce invalid modes or display loss. PLL search uses bounded integer math and can fail on overflow or VCO range mismatch. Tile memory layout depends on `fix.type_aux` stride encoding and `xres_virtual`. Timing checks mutate `var` by rounding horizontal fields. Text/tile helpers assume classic 8x16, 256-glyph text fonts for `svga_settile()`.

## Test and Build Signals
Build signals include successful export resolution for SVGA drivers. Runtime signals include valid mode acceptance/rejection, correct CRT timing register programming, stable PLL output close to requested clock, working VGA text/tile console rendering, cursor shape/position in tile mode, and correct format selection for supported bpp layouts.
