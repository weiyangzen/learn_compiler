# Research: sources/linux/drivers/media/platform/sunxi/sun6i-mipi-csi2/Makefile

## Purpose
This Makefile builds the sun6i MIPI CSI-2 receiver driver.

## Important APIs/Data Structures
It defines `sun6i-mipi-csi2-y += sun6i_mipi_csi2.o` and gates the final object with `obj-$(CONFIG_VIDEO_SUN6I_MIPI_CSI2)`.

## Control Flow
When the Kconfig symbol is enabled, Kbuild compiles the one implementation file and links it as the `sun6i-mipi-csi2` object.

## Dependencies
It depends on `sun6i_mipi_csi2.c` and its headers `sun6i_mipi_csi2.h` and `sun6i_mipi_csi2_reg.h`.

## Integration Points
The built object registers a platform driver that exposes the CSI-2 receiver as an async V4L2 subdev.

## Risks
Because all logic is in one C file, Makefile risk is low. Renaming the implementation file or symbol would break object selection.

## Test/Build Signals
Successful link of `sun6i-mipi-csi2.o` under `CONFIG_VIDEO_SUN6I_MIPI_CSI2=y/m` is the main signal.
