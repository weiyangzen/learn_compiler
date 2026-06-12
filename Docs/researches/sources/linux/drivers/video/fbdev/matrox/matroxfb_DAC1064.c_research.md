# Research: sources/linux/drivers/video/fbdev/matrox/matroxfb_DAC1064.c

## Purpose
This file implements output and RAMDAC support for Matrox Mystique and G-series boards using the MGA1064/DAC1064-style DAC, including G100/G200/G400 and G450/G550 paths. It computes pixel/system clocks, initializes DAC register images, handles output routing, and exports `matrox_switch` implementations for the base driver.

## Important APIs and Data Structures
Exported interfaces include `matrox_mystique`, `matrox_G100`, `DAC1064_global_init()`, and `DAC1064_global_restore()`. Important helpers are `DAC1064_calcclock()`, `DAC1064_setpclk()`, `DAC1064_setmclk()`, `DAC1064_init_1()`, `DAC1064_init_2()`, `DAC1064_restore_1()`, `MGA1064_init()`, `MGAG100_init()`, `MGA1064_preinit()`, `MGAG100_preinit()`, `MGA1064_reset()`, `MGAG100_reset()`, `MGA1064_restore()`, `MGAG100_restore()`, and G450-specific `g450_set_plls()`, `g450_mclk_init()`, `g450_memory_init()`, and `g450_preinit()`. Static tables `MGA1064_DAC_regs[]` and `MGA1064_DAC[]` define the DAC register save/restore image.

## Control Flow
The base driver selects a `matrox_switch` for a board, then calls its `preinit`, `reset`, `init`, and `restore` hooks. Preinit sets device capabilities, output descriptors, PLL feature limits, memory/PCI options, and chip-specific defaults. Init builds a DAC register image from the requested fbdev timing and color depth, calls common VGA initialization, and prepares palette data. Restore writes PCI/VGA/DAC state and selected PLLs back to hardware. For G450/G550, clock computation delegates to `g450_pll.c`, and global init chooses output routing and CRTC2/video PLL behavior.

## Dependencies
The file depends on `matroxfb_DAC1064.h`, `matroxfb_misc.h` for clock/VGA helpers, `matroxfb_accel.h`, `g450_pll.h`, `linux/matroxfb.h` output mode constants, PCI config access, Matrox MMIO macros, and base driver structures in `matroxfb_base.h`.

## Integration Points
`matroxfb_base.c` uses the exported switches in its board table for Mystique and G-series devices. `matroxfb_crtc2.c` calls `DAC1064_global_init()` and `DAC1064_global_restore()` when programming the secondary head. G450/G550 paths integrate with the G450 PLL module and with output descriptors configured in `struct matrox_fb_info.outputs[]`.

## Risks
Clock and memory initialization are highly hardware-specific and include comments warning about PCI lockups if MCLK is stopped. Many paths are guarded by Kconfig macros, so symbol availability depends on configuration. G450 output routing must coordinate CRTC1, CRTC2, DAC2, DFP/TMDS, and video PLL choices; inconsistent `outputs[]` state can misprogram clocks or power. PLL lock loops can take significant time and report failures only through printk.

## Test and Build Signals
Build coverage should include Mystique, G100/G200/G400, and G450/G550 configurations. Runtime signals include successful mode set through `matroxfb_set_par()`, no SYSPLL/pixel PLL lock errors, correct palette at 8/16/24/32 bpp, correct output routing for monitor/secondary/DFP combinations, and clean exported symbol resolution for DAC1064 globals and Matrox switches.
