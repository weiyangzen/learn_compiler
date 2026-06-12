# Research: sources/linux/drivers/phy/mscc/Kconfig

## Purpose
This Kconfig file defines the Microsemi/Microchip Ocelot SerDes PHY build option. It makes the SerDes muxing driver available to configurations that can provide OF-described devices and syscon-backed HSIO registers.

## Important APIs/Data Structures
The file defines `CONFIG_PHY_OCELOT_SERDES`, a tristate symbol with prompt text for the Microsemi Ocelot SerDes PHY driver. It selects `GENERIC_PHY`.

## Control Flow
Kconfig evaluates `PHY_OCELOT_SERDES` only when `OF` and `MFD_SYSCON` are available. If enabled, the matching Makefile includes `phy-ocelot-serdes.o` in the build.

## Dependencies
The configuration depends on Open Firmware device description and the syscon/regmap MFD support used by the driver to access HSIO registers. Generic PHY support is selected automatically.

## Integration Points
This symbol is consumed by `sources/linux/drivers/phy/mscc/Makefile`. At runtime, the built driver matches `mscc,vsc7514-serdes` and provides PHYs to Ethernet or PCIe-related consumers through OF PHY references.

## Risks
Missing or incomplete dependencies could expose the driver in builds lacking syscon or OF helpers. Overly strict dependencies could prevent compile-test coverage for the Ocelot SerDes code.

## Test/Build Signals
Useful signals are compile tests with `CONFIG_PHY_OCELOT_SERDES=y` and `m`, plus successful inclusion of `phy-ocelot-serdes.o`. Runtime signals require device-tree binding and successful regmap acquisition from the parent syscon or named IO resource fallback.
