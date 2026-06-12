# Research: sources/linux/drivers/net/mdio/Kconfig

## Purpose
Defines configuration symbols for the MDIO helper layer, firmware accessors, hardware MDIO controllers, I2C/regmap libraries, USB adapter, and MDIO mux drivers under `PHYLIB`.

## Important APIs/Data Structures
The important data is Kconfig symbol topology: `FWNODE_MDIO`, `OF_MDIO`, `ACPI_MDIO`, controller symbols such as `MDIO_ASPEED`, `MDIO_IPQ4019`, `MDIO_MSCC_MIIM`, library symbols such as `MDIO_BITBANG`, `MDIO_I2C`, `MDIO_REGMAP`, and mux symbols such as `MDIO_BUS_MUX*`.

## Control Flow
There is no runtime control flow. Build selection is controlled through `tristate`, `def_tristate`, `depends on`, `select`, and defaults. Generic firmware helpers follow `ACPI`/`OF`; mux variants select the common `MDIO_BUS_MUX`; Octeon/Thunder select shared `MDIO_CAVIUM`.

## Dependencies
Most entries depend on `PHYLIB`; many also require `OF_MDIO`, `HAS_IOMEM`, `COMMON_CLK`, `I2C`, `USB`, `REGMAP_MMIO`, `MFD_SYSCON`, `GPIOLIB`, or SoC architecture symbols with `COMPILE_TEST` fallback.

## Integration Points
This file determines which objects in the MDIO Makefile can be compiled and which helpers are available to Ethernet, PHY, SFP, and platform drivers.

## Risks
Incorrect dependencies can create link failures, missing helper symbols, or build exposure on unsupported architectures. Library-mode symbols such as `MDIO_I2C` and `MDIO_REGMAP` intentionally have no prompt and must be selected by users.

## Test/Build Signals
Signals are Kconfig dependency resolution, allmodconfig/COMPILE_TEST coverage, and expected module names such as `mdio-gpio`, `mdio-mux-gpio`, `mdio-mvusb`, or SoC-specific controller objects appearing only when their symbols are enabled.
