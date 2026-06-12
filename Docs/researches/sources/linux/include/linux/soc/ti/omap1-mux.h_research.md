# Research: sources/linux/include/linux/soc/ti/omap1-mux.h

## Purpose
Defines OMAP1 pin-mux configuration indexes and the `omap_cfg_reg()` helper used by legacy board and peripheral setup.

## Important APIs/Data Structures
`enum omap7xx_index` and `enum omap1xxx_index` enumerate muxable pins/functions across OMAP7xx and OMAP15xx/16xx-era SoCs. `omap_cfg_reg(unsigned long reg_cfg)` programs a mux entry when `CONFIG_OMAP_MUX` is enabled; otherwise it returns zero.

## Control Flow
Board code calls `omap_cfg_reg()` with one of the configuration values during early setup or device initialization to select pin functions.

## Dependencies
Depends on legacy OMAP mux implementation and SoC-specific mux tables selected by configuration.

## Integration Points
OMAP1 board files and peripheral drivers use these constants to configure UART, USB, MMC, DSP, camera, and other pin functions.

## Risks
Using the wrong enum entry can route a peripheral to the wrong pin. The disabled stub returning success can hide missing mux configuration in non-target builds.

## Test/Build Signals
Build signals include `CONFIG_OMAP_MUX` and disabled builds. Runtime signals include peripherals appearing on expected pins and mux programming errors surfacing during board bring-up.
