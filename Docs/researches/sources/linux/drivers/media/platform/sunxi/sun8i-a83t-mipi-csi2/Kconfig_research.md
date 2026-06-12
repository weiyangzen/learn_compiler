# Research: sources/linux/drivers/media/platform/sunxi/sun8i-a83t-mipi-csi2/Kconfig

## Purpose
This Kconfig defines `VIDEO_SUN8I_A83T_MIPI_CSI2`, the Allwinner A83T MIPI CSI-2 controller plus integrated D-PHY driver.

## Important APIs/Data Structures
The symbol selects media controller, V4L2 subdev API, V4L2 fwnode parsing, regmap MMIO, generic PHY, and generic MIPI D-PHY helpers.

## Control Flow
The tristate enables the composite object containing both CSI-2 receiver and D-PHY provider code. It appears when V4L2 platform/video, Sunxi or compile-test, PM, clocks, and reset support are available.

## Dependencies
Dependencies are `V4L_PLATFORM_DRIVERS`, `VIDEO_DEV`, `ARCH_SUNXI || COMPILE_TEST`, `PM`, `COMMON_CLK`, and `RESET_CONTROLLER`.

## Integration Points
Unlike the sun6i MIPI CSI-2 driver, this option includes its own D-PHY implementation, which is registered as a generic PHY provider by the same platform device.

## Risks
The driver requires several SoC clocks and hardware-specific initialization magic, so compile success does not imply runtime portability to other Allwinner CSI-2 blocks.

## Test/Build Signals
Build signals are successful compilation of both receiver and D-PHY objects. Runtime signals include subdev registration and PHY provider registration.
