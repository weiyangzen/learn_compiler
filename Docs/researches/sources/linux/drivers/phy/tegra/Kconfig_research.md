# Research: sources/linux/drivers/phy/tegra/Kconfig

## Purpose
This Kconfig file exposes NVIDIA Tegra XUSB pad controller support and the Tegra194/Tegra234 PIPE2UPHY generic PHY driver.

## Important APIs/Data Structures
The symbols are `PHY_TEGRA_XUSB` and `PHY_TEGRA194_P2U`. XUSB depends on `ARCH_TEGRA && USB_SUPPORT` and selects USB helper subsystems. P2U depends on `ARCH_TEGRA || COMPILE_TEST` and selects `GENERIC_PHY`.

## Control Flow
There is no runtime flow. The selected symbols feed the Tegra Makefile. `PHY_TEGRA_XUSB` builds an aggregate object with SoC-specific parts; `PHY_TEGRA194_P2U` builds `phy-tegra194-p2u.o`.

## Dependencies
XUSB depends on USB common/connection/PHY infrastructure. P2U depends only on generic PHY and Tegra or compile-test availability.

## Integration Points
The options support Tegra USB pad control and PCIe PIPE-to-UPHY blocks consumed by Tegra PCIe controllers.

## Risks
XUSB is not available under compile-test for non-Tegra targets because it requires `ARCH_TEGRA`. P2U is compile-testable and may catch generic build issues more broadly.

## Test/Build Signals
Expected build output is the aggregate `phy-tegra-xusb.o` when XUSB is enabled and `phy-tegra194-p2u.o` when P2U is enabled.
