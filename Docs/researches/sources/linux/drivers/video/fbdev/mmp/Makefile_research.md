# Research: sources/linux/drivers/video/fbdev/mmp/Makefile

## Purpose

The top-level MMP display Makefile builds the shared Marvell MMP display framework and descends into hardware, panel, and framebuffer subdirectories.

## Important APIs/Data Structures

It adds `mmp_disp.o hw/ panel/ fb/` when `CONFIG_MMP_DISP` is enabled and defines `mmp_disp-y += core.o`.

## Control Flow

There is no runtime flow. Kbuild composes `core.o` into `mmp_disp` and builds subdirectory objects according to their own configuration symbols.

## Dependencies

The Makefile depends on `CONFIG_MMP_DISP` and the subordinate Makefiles under `hw`, `panel`, and `fb`.

## Integration Points

It integrates the common path/panel registry in `core.c` with the hardware controller, SPI panel, and framebuffer buffer driver modules.

## Risks

Subdirectories are visited whenever `MMP_DISP` is enabled, but their objects still depend on narrower symbols. Misconfigured dependencies can expose modules without the platform data they need at runtime.

## Test/Build Signals

Build signals are successful `mmp_disp` object creation and conditional traversal of `hw`, `panel`, and `fb`. Runtime signals are exported symbols from `core.o` resolving for panel and fb drivers.
