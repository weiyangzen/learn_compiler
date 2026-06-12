# Research: sources/linux/drivers/phy/allwinner/Kconfig

## Purpose

This file defines configuration options for Allwinner PHY drivers, including sunxi USB2 PHYs, A31 MIPI D-PHY, sun9i USB host PHYs, and H6 USB3 PHYs.

## Important APIs/Data Structures

- `PHY_SUN4I_USB` selects `GENERIC_PHY` and `USB_COMMON` and depends on reset, extcon, power supply, USB support, and MMIO.
- `PHY_SUN6I_MIPI_DPHY` selects `GENERIC_PHY`, `GENERIC_PHY_MIPI_DPHY`, and `REGMAP_MMIO`.
- `PHY_SUN9I_USB` selects `USB_COMMON` and `GENERIC_PHY`.
- `PHY_SUN50I_USB3` selects `GENERIC_PHY` for the H6 USB3-capable combo PHY.

## Control Flow

- The file declares four tristate symbols under the Allwinner PHY category.
- Each symbol gates one source file in the Allwinner PHY Makefile.
- Help text describes the SoC family and rough hardware block controlled by each driver.

## Dependencies

- Architecture or compile-test gating through `ARCH_SUNXI || COMPILE_TEST`.
- Common requirements include `HAS_IOMEM`, `RESET_CONTROLLER`, `COMMON_CLK`, `EXTCON`, `POWER_SUPPLY`, `USB_SUPPORT`, and `OF` depending on the driver.
- Generic PHY and MIPI D-PHY frameworks are selected as needed.

## Integration Points

- The top-level PHY Kconfig sources this file.
- `drivers/phy/allwinner/Makefile` consumes these symbols to build the corresponding objects.
- Device tree compatibles in the source files determine actual runtime binding.

## Risks

- USB OTG support in `PHY_SUN4I_USB` relies on extcon and power-supply infrastructure; missing dependencies would break probe paths.
- MIPI D-PHY support depends on generic timing validation and regmap MMIO.
- Compile-test coverage depends on non-SoC dependencies being complete.

## Test/Build Signals

- Enabling each symbol should compile its object file.
- `COMPILE_TEST` builds should validate non-SUNXI dependency declarations.
- Runtime signals are platform driver binding through Allwinner device tree compatibles and registered PHY providers.
