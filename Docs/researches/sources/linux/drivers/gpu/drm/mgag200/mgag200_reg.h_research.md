# Research: sources/linux/drivers/gpu/drm/mgag200/mgag200_reg.h

## Purpose
`mgag200_reg.h` is the register-definition header for the mgag200 driver. It collects MMIO offsets, VGA indexed-register addresses, PCI option offsets, DAC/RAMDAC register indices, CRTC2/video/texture-engine definitions, and bitfields used by core mode-setting, PLL programming, DDC, BMC sync, and variant initialization.

## Important APIs/Data Structures
- Core MMIO registers include drawing engine/status, interrupt, `MGAREG_VCOUNT`, `MGAREG_OPMODE`, `MGAREG_MEMCTL`, and memory miscellaneous registers.
- VGA register addresses and bits include sequencer, CRTC, CRTC extension, misc output/input, sync polarity, clock select, screen-off, CRTC protect, and MGA mode bits.
- PCI option offsets include `PCI_MGA_OPTION`, `PCI_MGA_OPTION2`, `PCI_MGA_OPTION3`, and `PCI_MGA_OPTION_HARDPWMSK`.
- DAC registers include `MGA1064_*` control, GPIO, PLL, remote-head, color-palette, and variant-specific PLL register indices.
- The header also contains older drawing, video overlay, and texture constants that are mostly not exercised by the listed KMS files.

## Control Flow
The header has no executable flow. Its constants are consumed by register access macros and by hardware-programming sequences in other mgag200 files.

## Dependencies
It depends on Linux `bits.h` for `BIT()` and `GENMASK()`. It is included through `mgag200_drv.h` by most mgag200 source files.

## Integration Points
`mgag200_mode.c` uses VGA/CRTC/format/status constants; variant files use PLL and option constants; `mgag200_ddc.c` and `mgag200_bmc.c` use DAC GPIO and remote-head registers; `mgag200_drv.c` uses PCI option constants and interrupt disable registers.

## Risks
- Many constants are legacy hardware values with limited local documentation; wrong reuse can silently corrupt display state.
- Several register names overlap direct and indirect DAC access conventions, so callers must use the correct access macro.
- The header is broad and includes unused engine/texture definitions, increasing the chance of stale constants.
- Bitfield expressions without parentheses in some macros require care when composing values.

## Test/Build Signals
Build signals include all mgag200 C files resolving register names. Runtime signals include correct PLL programming, DDC GPIO behavior, BMC coordination, mode timing, and absence of register-index mixups during modeset.
