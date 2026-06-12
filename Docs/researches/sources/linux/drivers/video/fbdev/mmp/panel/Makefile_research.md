# Research: sources/linux/drivers/video/fbdev/mmp/panel/Makefile

## Purpose

The MMP panel Makefile builds panel drivers for the Marvell MMP display subsystem.

## Important APIs/Data Structures

It maps `CONFIG_MMP_PANEL_TPOHVGA` to `tpo_tj032md01bw.o`.

## Control Flow

There is no runtime flow. Kbuild conditionally compiles the panel driver object.

## Dependencies

The Makefile depends on the `MMP_PANEL_TPOHVGA` Kconfig symbol.

## Integration Points

It connects the TPO HVGA SPI panel driver to the broader MMP display build.

## Risks

Only one panel object is listed in this subset, so additional panels require Makefile extension. Runtime success still depends on SPI device registration and platform data.

## Test/Build Signals

Build signal is `tpo_tj032md01bw.o` being compiled when the symbol is enabled. Runtime signals are covered by the panel driver's probe and registration path.
