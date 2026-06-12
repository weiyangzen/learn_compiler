# Research: sources/linux/drivers/media/platform/sunxi/sun4i-csi/Makefile

## Purpose
This Makefile builds the sun4i CSI composite driver object.

## Important APIs/Data Structures
Kbuild variable `sun4i-csi-y` aggregates `sun4i_csi.o`, `sun4i_dma.o`, and `sun4i_v4l2.o`. `obj-$(CONFIG_VIDEO_SUN4I_CSI)` selects the final composite object.

## Control Flow
When `VIDEO_SUN4I_CSI` is enabled, Kbuild compiles the three implementation units and links them into `sun4i-csi.o`. Built-in versus module output follows the tristate value.

## Dependencies
It depends on the Kconfig symbol and on all three listed C files exporting/importing the shared declarations from `sun4i_csi.h`.

## Integration Points
The split mirrors driver responsibilities: platform probe and media graph setup in `sun4i_csi.c`, vb2/DMA interrupt handling in `sun4i_dma.c`, and V4L2 ioctl/subdev operations in `sun4i_v4l2.c`.

## Risks
Removing one object breaks unresolved references such as `sun4i_csi_dma_register`, `sun4i_csi_v4l2_register`, or the subdev ops symbols. The module name differs in punctuation from the Kconfig help text's underscore spelling.

## Test/Build Signals
Successful link of `sun4i-csi.o` is the primary signal. Undefined-symbol errors would indicate a mismatch between this Makefile and `sun4i_csi.h` declarations.
