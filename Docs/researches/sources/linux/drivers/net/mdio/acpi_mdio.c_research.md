# Research: sources/linux/drivers/net/mdio/acpi_mdio.c

## Purpose
Provides ACPI-specific helper registration for MDIO buses and their PHY child devices.

## Important APIs/Data Structures
Exports `__acpi_mdiobus_register(struct mii_bus *mdio, struct fwnode_handle *fwnode, struct module *owner)`. It uses `fwnode_for_each_child_node`, `acpi_get_local_address`, `ACPI_COMPANION_SET`, and `fwnode_mdiobus_register_phy`.

## Control Flow
The helper masks all PHY addresses to prevent auto probing, registers the `mii_bus` with `__mdiobus_register`, associates the ACPI companion with the bus device, iterates ACPI child nodes, reads each child local address, skips invalid addresses, and registers explicit PHY devices through the fwnode helper.

## Dependencies
Depends on ACPI, generic fwnode MDIO helpers, PHYLIB, and MDIO bus registration APIs.

## Integration Points
ACPI-aware MDIO controller drivers can call this helper instead of open-coding ACPI child parsing. It feeds into the same PHY device model as OF-based registration.

## Risks
The helper ignores child nodes with missing/invalid addresses and logs missing devices only for `-ENODEV`. Since auto probing is masked, firmware description quality directly determines which PHYs appear.

## Test/Build Signals
Build requires `CONFIG_ACPI_MDIO`. Runtime signals are a registered ACPI-backed `mii_bus`, PHY devices instantiated for valid child addresses, fallback polling/IRQ behavior delegated to fwnode helpers, and no scan of undescribed PHY addresses.
