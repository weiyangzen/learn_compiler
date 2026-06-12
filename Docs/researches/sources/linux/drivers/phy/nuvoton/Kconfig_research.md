# Research: sources/linux/drivers/phy/nuvoton/Kconfig

## Purpose
This Kconfig file exposes the Nuvoton MA35 USB2.0 PHY driver option. It gates the driver for MA35 SoCs while allowing compile-test coverage outside that architecture.

## Important APIs/Data Structures
The file defines `CONFIG_PHY_MA35_USB`, a tristate symbol for the Nuvoton MA35 USB2.0 PHY driver. It selects `GENERIC_PHY`.

## Control Flow
Kconfig makes the symbol available when `ARCH_MA35` or `COMPILE_TEST` is set and `OF` support is present. When enabled, the directory Makefile builds `phy-ma35d1-usb2.o`.

## Dependencies
The declared dependencies are MA35 architecture or compile-test mode, Open Firmware, and generic PHY support through selection.

## Integration Points
The symbol is consumed by `sources/linux/drivers/phy/nuvoton/Makefile`. The resulting driver matches `nuvoton,ma35d1-usb2-phy` devices and registers a generic PHY provider.

## Risks
The option depends on OF because the driver obtains syscon and clock resources from the device tree. Removing that dependency would expose invalid build or probe paths. Too narrow an architecture dependency could reduce build coverage.

## Test/Build Signals
Expected signals are successful builds with `CONFIG_PHY_MA35_USB=y` or `m`, including compile-test configurations. Runtime signal is successful probe and PHY power-on on a device-tree-described MA35 USB2 PHY.
