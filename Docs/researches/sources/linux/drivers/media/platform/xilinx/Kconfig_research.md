# Research: sources/linux/drivers/media/platform/xilinx/Kconfig

## Purpose
This Kconfig file declares the Xilinx media platform driver options: the composite Video IP pipeline driver, CSI-2 Rx subsystem, Test Pattern Generator, and Video Timing Controller.

## Important APIs/data structures
The exported configuration symbols are `VIDEO_XILINX`, `VIDEO_XILINX_CSI2RXSS`, `VIDEO_XILINX_TPG`, and `VIDEO_XILINX_VTC`. `VIDEO_XILINX` selects media-controller, V4L2 subdev API, contiguous DMA videobuf2, and V4L2 fwnode support.

## Control flow
Kconfig selection gates compilation. Enabling `VIDEO_XILINX` makes the composite driver available; the CSI-2, TPG, and VTC options depend on it. Enabling TPG selects VTC.

## Dependencies
The base driver depends on `V4L_PLATFORM_DRIVERS`, `VIDEO_DEV`, `OF`, and `HAS_DMA`. Subfeatures depend on `VIDEO_XILINX`, and TPG adds an automatic dependency on `VIDEO_XILINX_VTC`.

## Integration points
These symbols are consumed by the local Makefile to build `xilinx-video.o`, `xilinx-csi2rxss.o`, `xilinx-tpg.o`, and `xilinx-vtc.o`. They also shape module availability for device-tree matched Xilinx video IP.

## Risks
Misconfigured symbols can build subdrivers without their expected graph peers or omit VTC support needed by TPG timing generation. The base option is marked experimental in its prompt, which signals API or hardware coverage limitations.

## Test/build signals
`make oldconfig` or menuconfig should expose these prompts when the dependencies are met. Object inclusion can be confirmed through `CONFIG_VIDEO_XILINX*` values and the corresponding Makefile outputs.
