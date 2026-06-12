# Research: sources/linux/drivers/media/platform/sunxi/sun6i-mipi-csi2/Kconfig

## Purpose
This Kconfig defines `VIDEO_SUN6I_MIPI_CSI2`, the Allwinner A31/V3-style MIPI CSI-2 receiver bridge driver.

## Important APIs/Data Structures
The symbol selects media controller, V4L2 subdev API, V4L2 fwnode parsing, generic MIPI D-PHY helpers, and `REGMAP_MMIO`.

## Control Flow
The tristate controls whether the single-object `sun6i-mipi-csi2` driver is built. It appears only when platform V4L2 support, PM, clocks, resets, and the external `PHY_SUN6I_MIPI_DPHY` dependency are available.

## Dependencies
Dependencies are `V4L_PLATFORM_DRIVERS`, `VIDEO_DEV`, `ARCH_SUNXI || COMPILE_TEST`, `PM`, `COMMON_CLK`, `RESET_CONTROLLER`, and `PHY_SUN6I_MIPI_DPHY`.

## Integration Points
This option gates the MIPI CSI-2 bridge used upstream of the sun6i CSI capture block. The driver registers a V4L2 subdev with sink/source pads and uses a generic PHY provider for the D-PHY.

## Risks
The external D-PHY dependency means the receiver cannot be selected alone. Compile-test coverage checks API compatibility but not the runtime graph with a sensor and downstream CSI block.

## Test/Build Signals
Build signals are successful compilation with generic PHY MIPI D-PHY APIs and regmap MMIO. Runtime configuration should expose the MIPI CSI-2 subdev in a media graph.
