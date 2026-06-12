# Research: sources/linux/drivers/video/fbdev/mmp/panel/Kconfig

## Purpose

`mmp/panel/Kconfig` defines the build option for the TPO HVGA TJ032MD01BW panel driver.

## Important APIs/Data Structures

The symbol is `MMP_PANEL_TPOHVGA`, a bool option depending on `SPI_MASTER`. It enables support for the SPI-commanded TPO HVGA panel.

## Control Flow

There is no runtime flow. Kconfig makes the panel driver selectable when SPI master support exists.

## Dependencies

The option depends on Linux SPI master support and is normally nested under the MMP display subsystem menu.

## Integration Points

It controls compilation of `tpo_tj032md01bw.o`, which registers an `mmp_panel` and binds to SPI devices named `tpo-hvga`.

## Risks

Selecting the panel driver alone does not guarantee the LCD-controller SPI host or matching platform data exists. The panel's runtime power callback is platform-data based.

## Test/Build Signals

Build signal is inclusion of the TPO panel object when selected. Runtime signals include SPI probe and panel registration with a matching MMP path.
