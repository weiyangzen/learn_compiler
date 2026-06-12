# Research: sources/linux/drivers/video/fbdev/matrox/matroxfb_Ti3026.c

## Purpose
This file implements Texas Instruments TVP3026 RAMDAC support for Matrox Millennium and Millennium II boards. It calculates pixel, loop, and memory PLL values, initializes DAC mode registers for different color depths, restores saved state, and exports the Millennium `matrox_switch`.

## Important APIs and Data Structures
The exported object is `matrox_millennium`. Internal functions include `Ti3026_calcclock()`, `Ti3026_setpclk()`, `Ti3026_init()`, `ti3026_setMCLK()`, `ti3026_ramdac_init()`, `Ti3026_restore()`, `Ti3026_reset()`, and `Ti3026_preinit()`. `DACseq[]` identifies DAC registers restored from `struct matrox_hw_state.DACreg`, and `MGADACbpp32[]` is the baseline DAC register image. Numerous `TVP3026_*` constants define palette, cursor, truecolor, mux, clock, PLL, color-key, and sense-test registers.

## Control Flow
`Ti3026_preinit()` marks Millennium capabilities, sets output 0 to the primary monitor output, configures PCI option bits, reads RAMDAC revision, stops/selects safe clocks, resets the accelerator, and prepares memory access. `Ti3026_reset()` initializes PLL feature limits and optionally programs MCLK. `Ti3026_init()` chooses DAC register values based on framebuffer depth, initializes VGA state, applies sync and cursor/interlace flags, updates interleave state, and computes pixel/loop PLLs. `Ti3026_restore()` writes PCI, VGA, CRTC extension, DAC registers, and PLLs back to hardware with lock waits.

## Dependencies
The file depends on `matroxfb_Ti3026.h`, `matroxfb_misc.h` for PLL/VGA helpers, `matroxfb_accel.h`, Linux Matrox output constants, PCI config access, DAC access helpers, Matrox MMIO macros, and Millennium-specific fields such as `minfo->accel.ramdac_rev`.

## Integration Points
`matroxfb_base.c` selects `matrox_millennium` for Millennium board entries. The switch hooks are invoked during probe, reset, mode set, and restore. The primary output descriptor is stored in `minfo->outputs[0]`, allowing the base mode-setting loop to treat Millennium output similarly to other Matrox outputs.

## Risks
PLL programming temporarily reroutes pixel clocks to program MCLK and includes long polling loops. Incorrect sequencing can leave PCLK/MCLK stopped or unlocked. 24 bpp handling depends on RAMDAC revision, interleave, and the `mga_24bpp_fix` flag. Register programming is compiled only under `CONFIG_FB_MATROX_MILLENIUM`, so board table and symbol declarations must match that configuration.

## Test and Build Signals
Build signals include `CONFIG_FB_MATROX_MILLENIUM` resolving `matrox_millennium`. Runtime signals include successful Millennium probe, stable MCLK and pixel PLL lock, correct 4/8/16/24/32 bpp output, hardware cursor state restoration, and absence of "Pixel PLL", "Loop PLL", or "Memory PLL not locked" errors.
