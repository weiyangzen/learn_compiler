# Research: sources/linux/drivers/video/fbdev/matrox/g450_pll.h

## Purpose
This header exposes the G450/G550 PLL helper interface to Matrox output code. It lets callers program a requested clock, convert an MNP value back to frequency, and conditionally restore an already computed PLL value.

## Important APIs and Data Structures
The public functions are `matroxfb_g450_setclk(struct matrox_fb_info *minfo, unsigned int fout, unsigned int pll)`, `g450_mnp2f(const struct matrox_fb_info *minfo, unsigned int mnp)`, and `matroxfb_g450_setpll_cond(struct matrox_fb_info *minfo, unsigned int mnp, unsigned int pll)`. The `pll` argument uses the `M_SYSTEM_PLL`, `M_PIXEL_PLL_*`, and `M_VIDEO_PLL` enum values from `matroxfb_base.h`.

## Control Flow
The header contains no runtime control flow. It defines the compile-time contract implemented by `g450_pll.c` and included by `matroxfb_DAC1064.c`.

## Dependencies
It includes `matroxfb_base.h` for `struct matrox_fb_info` and PLL identifiers. Consumers also indirectly rely on DAC1064 register definitions through the implementation.

## Integration Points
G450/G550 output initialization uses `matroxfb_g450_setclk()` to compute and program pixel or video PLL values. Restore paths use `matroxfb_g450_setpll_cond()` to avoid redundant DAC writes, and timing code uses `g450_mnp2f()` to replace requested clocks with the actual programmed frequency.

## Risks
The header intentionally exposes low-level PLL control, so callers must pass valid PLL IDs and frequencies in the units expected by the implementation. Because the functions manipulate shared hardware registers, callers need to respect the locking and sequencing conventions used by the implementation.

## Test and Build Signals
Build coverage requires this header to match the definitions and exports in `g450_pll.c`. Runtime coverage comes from G450/G550 mode setting, dual-head output changes, and successful module linkage when `CONFIG_FB_MATROX_G` selects `g450_pll.o`.
