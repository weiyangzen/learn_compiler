# Research: sources/linux/drivers/media/platform/ti/am437x/Kconfig

## Purpose
This Kconfig file defines the AM437x VPFE video capture driver option.

## Important APIs/Data Structures
`VIDEO_AM437X_VPFE` is a tristate option named "TI AM437x VPFE video capture driver". It depends on `V4L_PLATFORM_DRIVERS`, `VIDEO_DEV`, and `SOC_AM43XX || COMPILE_TEST`. It selects media controller, V4L2 subdevice API, vb2 DMA-contig, and V4L2 fwnode support.

## Control Flow
When enabled, the subdirectory Makefile builds `am437x-vpfe.o`. The C implementation uses the selected support to register a V4L2 capture node, parse fwnode graph endpoints, bind async subdevices, and allocate DMA-contiguous vb2 buffers.

## Dependencies
The Kconfig dependencies match an AM43xx SoC capture block while allowing compile testing outside the target architecture. The selected symbols provide the media graph and buffer infrastructure used by the driver.

## Integration Points
This file is sourced by the parent TI Kconfig. Its symbol is consumed by `sources/linux/drivers/media/platform/ti/am437x/Makefile`.

## Risks
The driver requires a connected subdevice described in firmware graph data; Kconfig can enable the object, but probe still fails without endpoint data, IRQs, and MMIO resources. The help text names the module `am437x-vpfe`, matching the object.

## Test/Build Signals
Build testing should cover built-in and module configurations. Runtime smoke testing should confirm DT graph parsing, async subdevice binding, and video-node registration on AM437x-compatible hardware or emulated compile-test builds.
