# Research: sources/linux/drivers/video/fbdev/mmp/Kconfig

## Purpose

`mmp/Kconfig` defines the top-level configuration menu for the Marvell MMP Display Subsystem framebuffer stack.

## Important APIs/Data Structures

The main symbol is `MMP_DISP`, a tristate menu option depending on `CPU_PXA910`, `CPU_MMP2`, or `COMPILE_TEST`. When enabled, it sources hardware controller, panel, and framebuffer submenus.

## Control Flow

There is no runtime flow. Kconfig uses `if MMP_DISP` to conditionally expose `hw/Kconfig`, `panel/Kconfig`, and `fb/Kconfig`.

## Dependencies

It depends on architecture or compile-test symbols and on the Kconfig files in the MMP subdirectories.

## Integration Points

This file is the configuration root for building `core.c`, hardware controller support, panel drivers, and the `mmp-fb` buffer driver.

## Risks

The top-level symbol can be enabled for compile testing, but runtime support still requires platform data and clocks supplied by MMP/PXA hardware. Subfeatures depend on additional subsystem symbols such as fbdev, clocks, I/O memory, and SPI.

## Test/Build Signals

Build signals include Kconfig visibility under supported SoCs and `COMPILE_TEST`, and successful propagation to the sourced submenus. Runtime signals are indirect through successful MMP display controller, panel, and framebuffer probe.
