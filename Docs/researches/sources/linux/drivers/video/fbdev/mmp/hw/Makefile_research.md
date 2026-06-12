# Research: sources/linux/drivers/video/fbdev/mmp/hw/Makefile

## Purpose

The MMP hardware Makefile builds the Marvell MMP display controller backend and optional LCD-controller SPI host.

## Important APIs/Data Structures

It maps `CONFIG_MMP_DISP_CONTROLLER` to `mmp_ctrl.o` and `CONFIG_MMP_DISP_SPI` to `mmp_spi.o`.

## Control Flow

There is no runtime flow. Kbuild conditionally compiles hardware backend objects based on Kconfig.

## Dependencies

The Makefile depends on symbols from `mmp/hw/Kconfig`.

## Integration Points

It provides the hardware objects used by the top-level MMP display Makefile. `mmp_ctrl.o` registers paths and overlay ops; `mmp_spi.o` exposes an SPI master for panel command traffic.

## Risks

The SPI object depends on controller state at runtime, so it is only meaningful with `mmp_ctrl.o`. Kconfig enforces that relationship.

## Test/Build Signals

Build signals are object inclusion matching the two configuration symbols. Runtime signals are controller and optional SPI host probe logs.
