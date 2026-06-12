# Research: sources/linux/drivers/phy/sunplus/Kconfig

## Purpose
This Kconfig file exposes the Sunplus SP7021 USB2 PHY driver.

## Important APIs/Data Structures
The sole symbol is `PHY_SUNPLUS_USB`, a tristate option depending on OF and `SOC_SP7021 || COMPILE_TEST`, and selecting `GENERIC_PHY`.

## Control Flow
There is no runtime flow. Enabling the symbol causes the adjacent Makefile to build `phy-sunplus-usb2.o`.

## Dependencies
The option requires device tree support and either the Sunplus SP7021 SoC target or compile-test coverage.

## Integration Points
The selected driver supports the SP7021 USB2 PHY controller, including charger-related PHY programming described in the help text.

## Risks
The symbol name is generic (`PHY_SUNPLUS_USB`) while the object is USB2-specific; future Sunplus PHY additions should avoid ambiguity.

## Test/Build Signals
Expected build signal is `CONFIG_PHY_SUNPLUS_USB=y/m` producing `phy-sunplus-usb2.o`.
