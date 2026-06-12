# Research: sources/linux/drivers/net/mdio/fwnode_mdio.c

## Purpose
Provides firmware-node-neutral helpers for creating and registering PHY devices from OF or ACPI child nodes on an MDIO bus.

## Important APIs/Data Structures
Exports `fwnode_mdiobus_phy_device_register` and `fwnode_mdiobus_register_phy`. It handles `struct phy_device`, `struct mii_timestamper`, optional PSE controls, fwnode references, IRQ lookup, `broken-turn-around`, and compatible strings for C45 PHYs.

## Control Flow
Registration first resolves optional timestamper and PHY ID. It either probes the PHY via `get_phy_device` or creates one from firmware-provided ID. ACPI nodes are attached directly and registered; OF nodes go through `fwnode_mdiobus_phy_device_register`, which handles IRQs, broken turnaround, node ownership, and `phy_device_register`. Optional PSE and timestamper pointers are then installed.

## Dependencies
Depends on PHYLIB, OF helpers for timestamper/PSE parsing, ACPI fwnode support, deferred probe state checks, and optional PSE controller support.

## Integration Points
Used by ACPI and generic firmware MDIO registration paths. It links firmware metadata to `phy_device` objects consumed by PHY drivers, timestamping providers, and power-sourcing equipment support.

## Risks
Reference management is important: fwnode handles and timestampers must be released on failure. Deferred IRQ providers can still defer registration. OF-only optional features are skipped for ACPI nodes.

## Test/Build Signals
Build requires `CONFIG_FWNODE_MDIO`. Runtime signals include PHY registration from OF/ACPI children, IRQ propagation to `bus->irq`, handling of `broken-turn-around`, successful timestamper registration, and clean unwinding when PSE or PHY registration fails.
