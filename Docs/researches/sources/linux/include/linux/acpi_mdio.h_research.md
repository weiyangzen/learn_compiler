# Research: sources/linux/include/linux/acpi_mdio.h

## Purpose
This header provides ACPI-aware registration for MDIO buses while preserving a normal MDIO fallback when ACPI MDIO support is disabled.

## Important APIs/Data Structures
`__acpi_mdiobus_register()` performs owner-aware ACPI registration. The inline `acpi_mdiobus_register()` passes `THIS_MODULE` when enabled or calls `mdiobus_register()` when disabled.

## Control Flow
MDIO drivers call `acpi_mdiobus_register()` with a bus and fwnode. Enabled builds parse/register ACPI child PHYs through the implementation. Disabled builds register the bus normally.

## Dependencies
It depends on PHY/MDIO bus types, fwnode handles, module ownership, and `CONFIG_ACPI_MDIO`.

## Integration Points
Ethernet MAC/MDIO drivers use it when supporting ACPI firmware descriptions of PHY devices.

## Risks
Fallback behavior can register the bus without ACPI child handling, so drivers must not assume ACPI PHY enumeration happened unless enabled.

## Test/Build Signals
Signals include ACPI MDIO enabled/disabled builds and PHY discovery on ACPI-described MDIO buses.
