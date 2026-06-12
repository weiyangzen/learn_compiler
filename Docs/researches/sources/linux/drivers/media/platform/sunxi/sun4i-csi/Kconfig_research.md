# Research: sources/linux/drivers/media/platform/sunxi/sun4i-csi/Kconfig

## Purpose
This Kconfig defines `VIDEO_SUN4I_CSI`, the Allwinner A10/A20 CMOS Sensor Interface V4L2 capture driver.

## Important APIs/Data Structures
The symbol is tristate and selects `MEDIA_CONTROLLER`, `VIDEO_V4L2_SUBDEV_API`, `VIDEOBUF2_DMA_CONTIG`, and `V4L2_FWNODE`. These selections match the driver's media graph, subdevice, contiguous DMA buffer, and firmware graph parsing usage.

## Control Flow
If dependencies are satisfied, the user can select built-in or module build. The help text states that the module name is `sun4i_csi`, while the local Makefile builds the composite `sun4i-csi.o`.

## Dependencies
The driver depends on `V4L_PLATFORM_DRIVERS`, `VIDEO_DEV`, `COMMON_CLK`, `RESET_CONTROLLER`, `HAS_DMA`, and either `ARCH_SUNXI` or `COMPILE_TEST`.

## Integration Points
The symbol gates `sources/linux/drivers/media/platform/sunxi/sun4i-csi/Makefile`. It enables the driver files that register a platform driver, V4L2/media devices, a local bridge subdev, and a vb2 DMA capture queue.

## Risks
Missing `HAS_DMA`, clock, or reset support prevents the option from appearing. Selecting it under `COMPILE_TEST` can reveal compile issues without guaranteeing runtime hardware coverage.

## Test/Build Signals
Build signals are successful compilation of `sun4i_csi.o`, `sun4i_dma.o`, and `sun4i_v4l2.o`, plus module alias generation for the compatible strings in the platform driver.
