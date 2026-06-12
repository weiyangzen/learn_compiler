# Research: sources/linux/include/linux/fwnode_mdio.h

## Purpose
This header connects the firmware-node abstraction to the MDIO Ethernet PHY registration path. It lets MDIO bus code register PHY devices described by generic firmware nodes rather than tying consumers to OF-only or ACPI-only helpers.

## Important APIs/Data Structures
The main APIs are `fwnode_mdiobus_phy_device_register()` for registering an already-created `struct phy_device` against a firmware child node and address, and `fwnode_mdiobus_register_phy()` for registering a PHY from a bus child fwnode. The data types are `struct mii_bus`, `struct phy_device`, and `struct fwnode_handle`.

## Control Flow
When `CONFIG_FWNODE_MDIO` is enabled, MDIO enumeration code can pass each child firmware node and PHY address to these helpers. The implementation handles PHY registration and firmware metadata association. When disabled, both helpers return `-EINVAL`.

## Dependencies
The header includes `linux/phy.h` and relies on PHYLIB/MDIO definitions plus the fwnode type.

## Integration Points
This is used by network drivers and MDIO bus registration code that parse firmware child nodes. It integrates firmware property data with PHY device creation.

## Risks
Disabled-config stubs fail with `-EINVAL`, so code paths must either depend on `CONFIG_FWNODE_MDIO` or handle failure. Firmware node lifetime and PHY device lifetime must be coordinated by the implementation.

## Test/Build Signals
Compile with and without `CONFIG_FWNODE_MDIO`. Runtime signals include MDIO bus enumeration from firmware nodes, PHY address handling, probe success for firmware-described Ethernet PHYs, and clean failure when support is disabled.
