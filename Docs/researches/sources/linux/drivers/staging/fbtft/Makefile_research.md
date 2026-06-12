# Research: sources/linux/drivers/staging/fbtft/Makefile

## Purpose
Builds the fbtft core and selected per-controller staging framebuffer drivers.

## Important APIs/Data Structures
`obj-$(CONFIG_FB_TFT) += fbtft.o` builds the core from `fbtft-core.o`, `fbtft-sysfs.o`, `fbtft-bus.o`, and `fbtft-io.o`. Subsequent `obj-$(CONFIG_FB_TFT_*)` lines map controller symbols to `fb_*.o` modules.

## Control Flow
kbuild first builds the shared fbtft core when enabled, then adds each selected panel driver object according to its Kconfig symbol.

## Dependencies
Depends on symbols from `fbtft/Kconfig` and source files in the same directory.

## Integration Points
All listed `fb_*.c` files rely on the core `fbtft.o` helpers and registration macros.

## Risks
`fb_ssd1325.o` is gated by `CONFIG_FB_TFT_SSD1305` rather than a distinct `CONFIG_FB_TFT_SSD1325`, while Kconfig has no `FB_TFT_SSD1325` entry. This can unexpectedly build SSD1325 support with SSD1305 selected and makes SSD1325 unselectable by its own symbol.

## Test/Build Signals
Build with representative `CONFIG_FB_TFT_*` symbols as modules and confirm each expected `fb_*.ko` appears; specifically inspect SSD1325 selection behavior.
