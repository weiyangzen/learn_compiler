# Research: sources/linux/drivers/media/platform/renesas/rcar-vin/Kconfig

## Purpose
This Kconfig entry defines the build option for the Renesas R-Car Video Input driver. It enables VIN capture support for R-Car Gen2/Gen3 and RZ/G1/G2 style systems and selects the media and buffer-management infrastructure needed by the driver.

## Important APIs/data structures
- `config VIDEO_RCAR_VIN` is a tristate option named "R-Car Video Input (VIN) Driver".
- Dependencies require `V4L_PLATFORM_DRIVERS`, `VIDEO_DEV`, `OF`, and either `ARCH_RENESAS` or `COMPILE_TEST`.
- Selected symbols are `MEDIA_CONTROLLER`, `VIDEO_V4L2_SUBDEV_API`, `VIDEOBUF2_DMA_CONTIG`, and `V4L2_FWNODE`.
- The help text documents the module name as `rcar-vin`.

## Control flow
There is no executable control flow. During kernel configuration, the option controls whether the adjacent Makefile builds the composite `rcar-vin.o` object.

## Dependencies
The option depends on V4L2 platform capture support, OF graph descriptions, media-controller graph support, V4L2 subdevice APIs, contiguous DMA-backed videobuf2 memory, and fwnode endpoint parsing.

## Integration points
It enables the core, DMA, and V4L2 pieces of the VIN driver. Complete camera operation also depends on companion subdevices such as sensors, CSI-2 receivers, and optionally the R-Car ISP channel selector.

## Risks
The Kconfig entry selects only the generic infrastructure and not all possible upstream subdevice drivers. Misconfigured kernels can build VIN without the sensor/CSI/ISP pieces needed for a board-level pipeline.

## Test/build signals
Configuration signals are `CONFIG_VIDEO_RCAR_VIN=y` or `m`. Build success should compile and link `rcar-core.o`, `rcar-dma.o`, and `rcar-v4l2.o` into the `rcar-vin` module or built-in object.
