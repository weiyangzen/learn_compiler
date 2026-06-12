# Research: sources/linux/drivers/gpu/drm/nouveau/dispnv04/hw.c

## Purpose

This file provides low-level NV04 display hardware helpers. It wraps VGA register access, controls head ownership and blanking, decodes and reads PLLs, saves/restores VGA fonts, and saves/loads complete CRTC/RAMDAC/palette/extended display state.

## Important APIs/Data Structures

- `NVWriteVgaSeq()`, `NVReadVgaSeq()`, `NVWriteVgaGr()`, and `NVReadVgaGr()` access legacy VGA sequencer and graphics registers.
- `NVSetOwner()` selects the head for shared VGA register ownership.
- `NVBlankScreen()` toggles sequencer blanking.
- `nouveau_hw_get_pllvals()`, `nouveau_hw_pllvals_to_clk()`, and `nouveau_hw_get_clock()` read and interpret PLL state.
- `nouveau_hw_save_vga_fonts()` saves or restores legacy VGA font planes.
- `nouveau_hw_save_state()`, `nouveau_hw_load_state()`, and `nouveau_hw_load_state_palette()` manage display state snapshots.

## Control Flow

State save optionally fixes bad NV11 VPLL values, then saves RAMDAC registers, VGA registers, palette data, and extended CRTC state into `struct nv04_mode_state`. State load protects VGA programming, restores RAMDAC, extended registers, palette, and VGA registers, then unprotects VGA. Font save/restore maps the first 64 KiB of VRAM, blanks screens, switches VGA planes, copies four 16 KiB font planes, restores VGA control registers, and unblanks. PLL helpers parse BIOS PLL descriptors, read one- or two-register PLL layouts, handle chipset special cases, and calculate clock rates.

## Dependencies

The file depends on Nouveau DRM/device metadata, NVIF MMIO reads/writes, BIOS PLL parsing, clock PLL programming, PCI config access for nForce memory clocks, timer polling, and register helpers/macros from `hw.h`, `disp.h`, and `nouveau_reg.h`.

## Integration Points

`crtc.c` calls save/load paths for mode set, restore, and palette updates. `disp.c` saves VGA fonts during display creation and restores them during destruction. `arb.c` uses `nouveau_hw_get_clock()` to calculate FIFO watermarks. DFP and DAC paths rely on the same saved mode state fields.

## Risks

This file touches many undocumented legacy registers and has hardware-specific timing requirements. Wrong head ownership can program the wrong CRTC. Palette and font access can lock up if bad PLL state is not corrected. State load ordering is important, especially engine control before LCD routing and retrace waits before certain GF4-era registers.

## Test/Build Signals

Build success confirms low-level helpers are available to the NV04 display backend. Runtime signals include reliable suspend/resume and driver unload restore, stable VGA font preservation when entering/leaving graphics mode, correct PLL-derived clocks, and no lockups during palette or extended CRTC programming.
