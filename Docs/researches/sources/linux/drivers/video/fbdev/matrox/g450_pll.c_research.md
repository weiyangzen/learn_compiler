# Research: sources/linux/drivers/video/fbdev/matrox/g450_pll.c

## Purpose
This file implements G450/G550 PLL programming for pixel, system, and video clocks. It searches for usable M/N/P divider values, tests hardware lock stability, caches working choices, writes DAC PLL registers, and exports clock helpers for other Matrox output code.

## Important APIs and Data Structures
Exported APIs are `matroxfb_g450_setclk()`, `g450_mnp2f()`, and `matroxfb_g450_setpll_cond()`. Internal helpers include `g450_mnp2vco()`, `g450_firstpll()`, `g450_nextpll()`, `g450_setpll()`, `g450_cmppll()`, `g450_isplllocked()`, `g450_findworkingpll()`, `g450_addcache()`, `g450_checkcache()`, and `__g450_setclk()`. It uses `struct matrox_fb_info`, `struct matrox_pll_limits`, `struct matrox_pll_cache`, and `struct matrox_hw_state`.

## Control Flow
`matroxfb_g450_setclk()` allocates temporary arrays for candidate MNP values and deltas, then delegates to `__g450_setclk()`. The internal path selects PLL-specific limits and cache, prepares hardware state for the target PLL, enumerates all legal candidates from `g450_firstpll()`/`g450_nextpll()`, orders them by frequency error, and either reuses a cached stable result or probes candidates with lock tests. Once a working value is chosen it updates hardware and cached state.

## Dependencies
The file depends on `g450_pll.h`, DAC1064 register definitions, base Matrox MMIO/DAC helpers, PCI config access for system PLL enablement, memory allocation, and DAC locking macros from `matroxfb_base.h`.

## Integration Points
`matroxfb_DAC1064.c` uses these helpers when computing and restoring G450/G550 primary and secondary output clocks. `struct matrox_fb_info` supplies per-device PLL limits and caches, and `matrox_hw_state.DACclk` is updated for system PLL state preservation.

## Risks
PLL lock probing is hardware-sensitive and relies on repeated DAC status reads. Candidate ordering intentionally prefers lower or non-near-minimum VCO choices in tie cases, so changes can affect display stability. The source as listed contains a duplicate `unsigned int found = 0;` declaration in `g450_findworkingpll()`, which is a direct compile-time risk. `__g450_setclk()` returns negative errno values for bad PLL IDs, no candidates, or allocation failure through the public wrapper.

## Test and Build Signals
Build signals include clean compilation with `CONFIG_FB_MATROX_G` and exported symbols resolving into DAC1064 code. Runtime signals include successful pixel/video/system PLL lock, no "PLL not locked" style failures from callers, stable mode switching across CRTC1/CRTC2, and cache hits preserving previously validated MNP values.
