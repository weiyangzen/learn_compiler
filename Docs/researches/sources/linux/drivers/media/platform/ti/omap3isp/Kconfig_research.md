# Research: sources/linux/drivers/media/platform/ti/omap3isp/Kconfig

## Purpose
Defines the Kconfig options for the TI OMAP3 camera ISP driver and its optional debug logging.

## Important APIs/data structures
- `config VIDEO_OMAP3` is a tristate option named "OMAP 3 Camera support".
- `config VIDEO_OMAP3_DEBUG` is a boolean option that enables debug messages when the main driver is enabled.
- The main option selects media controller, V4L2 subdevice API, VB2 DMA-contig, MFD syscon, and V4L2 fwnode support.

## Control flow
- Kconfig dependency resolution controls whether the OMAP3 ISP object is built. `VIDEO_OMAP3` requires V4L platform drivers, V4L2 video and I2C support, OMAP3 with IOMMU or compile-test, common clocks, and OF.
- If `VIDEO_OMAP3_DEBUG` is enabled, the Makefile adds `-DDEBUG` for the driver.

## Dependencies
Depends on Linux media Kconfig symbols, OF, common clock support, and OMAP IOMMU when building for OMAP3. It conditionally selects `ARM_DMA_USE_IOMMU` when OMAP IOMMU is present.

## Integration points
The option gates compilation of `omap3-isp.o` in the local Makefile. Selected features line up with driver code that uses media-controller topology, async subdevices, fwnode endpoint parsing, syscon, and VB2 DMA-contig buffers.

## Risks
Compile-test builds can expose code to non-OMAP architectures, so dependencies must cover all APIs used by the driver. Runtime use still expects OMAP3-compatible hardware, IOMMU behavior, clocks, regulators, syscon, and device-tree endpoints even if compilation succeeds.

## Test/build signals
Build signals are `CONFIG_VIDEO_OMAP3=m/y` producing the composite `omap3-isp` driver and `CONFIG_VIDEO_OMAP3_DEBUG=y` adding debug compilation. Configuration failures should point to missing V4L2, I2C, OF, common clock, or IOMMU-related dependencies.
