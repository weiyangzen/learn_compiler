# Research: sources/linux/drivers/video/fbdev/matrox/matroxfb_DAC1064.h

## Purpose
This header defines the DAC1064/MGA1064 register map and public hooks used by Matrox Mystique and G-series output code. It provides register offsets, bit masks, positional indices for saved DAC state, and conditionally exported switch/global function declarations.

## Important APIs and Data Structures
Public declarations include `extern struct matrox_switch matrox_mystique`, `extern struct matrox_switch matrox_G100`, `DAC1064_global_init()`, and `DAC1064_global_restore()` under the appropriate Kconfig guards. Register constants cover palette access, cursor registers, `M1064_XMULCTRL`, `M1064_XPIXCLKCTRL`, `M1064_XGENCTRL`, `M1064_XMISCCTRL`, GPIO registers, system/pixel/video PLL registers, output connector control, power control, and pan mode. `enum POS1064` maps saved-state array indices to DAC registers.

## Control Flow
The header has no runtime control flow. Its constants are consumed by `matroxfb_DAC1064.c`, `g450_pll.c`, `i2c-matroxfb.c`, and CRTC2/global restore paths to address the same hardware registers consistently.

## Dependencies
It includes `matroxfb_base.h` for `struct matrox_fb_info`, `struct matrox_switch`, and feature flags. Public declarations are gated by `CONFIG_FB_MATROX_MYSTIQUE`, `CONFIG_FB_MATROX_G`, and `NEED_DAC1064`.

## Integration Points
The base driver board table references the declared switches. G450 PLL code uses the PLL register definitions. I2C code uses `DAC_XGENIOCTRL`/`DAC_XGENIODATA` equivalents from the base header and this DAC register family. Saved DAC state in `struct matrox_hw_state.DACreg` is indexed by `enum POS1064`.

## Risks
Register constants encode hardware ABI; incorrect values can corrupt display output or clocks. The `POS1064` order must stay synchronized with `MGA1064_DAC_regs[]` and `MGA1064_DAC[]` in the C file. Several bit definitions share values with chip-specific meanings, such as G200/G400 versus G450 pixel clock source selection, so callers must account for `devflags.g450dac`.

## Test and Build Signals
Build tests should verify all users compile under Mystique-only, G-only, and combined configurations. Runtime validation comes indirectly from correct DAC restore, cursor/palette operation, G450 PLL programming, output connector selection, and I2C GPIO access.
