# Research: sources/linux/drivers/media/platform/microchip/Kconfig

## Purpose
This Kconfig fragment exposes Microchip media platform driver options for ISC, XISC, their shared base, and CSI2DC. It controls which V4L2/media components are available for AT91-class systems or compile-test builds.

## Important APIs/data structures
The symbols are `VIDEO_MICROCHIP_ISC`, `VIDEO_MICROCHIP_XISC`, `VIDEO_MICROCHIP_ISC_BASE`, and `VIDEO_MICROCHIP_CSI2DC`. ISC/XISC select media controller, V4L2 subdevice APIs, DMA-contiguous vb2 support, MMIO regmap support, V4L2 fwnode parsing, and the shared base. CSI2DC selects media controller, subdevice API, and fwnode support.

## Control flow
Selecting ISC or XISC automatically selects the hidden common base. CSI2DC is independent and can be built as its own helper bridge module. All user-visible symbols are tristate options gated by platform-driver and video-device dependencies.

## Dependencies
The visible drivers depend on `V4L_PLATFORM_DRIVERS`, `VIDEO_DEV`, `COMMON_CLK` where clock programming is needed, and `ARCH_AT91 || COMPILE_TEST`. CSI2DC additionally requires `OF`.

## Integration points
These symbols are consumed by the sibling Makefile to decide whether to build `microchip-isc`, `microchip-xisc`, `microchip-isc-common`, and `microchip-csi2dc`. The selections ensure the media graph, async subdevices, contiguous DMA buffers, and fwnode parsing APIs are available.

## Risks
The hidden base symbol is selected by both ISC variants, so build/link issues can affect both device drivers. The options assume OF/fwnode-described camera graphs; missing dependencies would surface as probe-time failures even if Kconfig builds.

## Test/build signals
Useful build checks are `CONFIG_VIDEO_MICROCHIP_ISC=m`, `CONFIG_VIDEO_MICROCHIP_XISC=m`, `CONFIG_VIDEO_MICROCHIP_CSI2DC=m`, and `COMPILE_TEST=y` on non-AT91 architectures. Runtime validation needs a device tree with endpoints and clocks matching the selected driver.
