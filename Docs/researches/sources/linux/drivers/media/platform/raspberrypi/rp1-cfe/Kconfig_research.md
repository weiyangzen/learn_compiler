# Research: sources/linux/drivers/media/platform/raspberrypi/rp1-cfe/Kconfig

## Purpose
This Kconfig file defines the Raspberry Pi RP1 Camera Front End video capture driver option.

## Important APIs/data structures
The key symbol is `VIDEO_RP1_CFE`. It is a tristate option depending on `VIDEO_DEV` and PM, and it selects the V4L2 subdev API, media controller, vb2 DMA-contig allocator, and V4L2 fwnode helpers.

## Control flow
When `VIDEO_RP1_CFE` is enabled, the local Makefile builds the multi-file `rp1-cfe` module or built-in object. The help text documents the module name as `rp1-cfe`.

## Dependencies
The symbol depends on core V4L2 video-device and runtime PM support. Its selects match the implementation's use of async fwnode sensor binding, media graph links, V4L2 subdev streams, and DMA-contiguous vb2 queues.

## Integration points
This Kconfig symbol gates `cfe.o`, `csi2.o`, `pisp-fe.o`, and `dphy.o` through the rp1-cfe Makefile. It also ensures compile-time availability of the media-controller and fwnode infrastructure used in probe and link setup.

## Risks
Missing `V4L2_FWNODE` or media-controller selections would break the async sensor/link setup. Unlike some platform drivers, this symbol does not explicitly restrict architecture, so compile-test style builds depend on the selected framework symbols being sufficient.

## Test/build signals
`CONFIG_VIDEO_RP1_CFE=m` should build `rp1-cfe.ko`. Kconfig parsing should expose the option whenever `VIDEO_DEV` and PM are enabled.
