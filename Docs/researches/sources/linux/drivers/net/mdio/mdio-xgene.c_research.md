# Research: sources/linux/drivers/net/mdio/mdio-xgene.c

## Purpose
Applied Micro X-Gene MDIO platform driver. It provides MDIO access for RGMII and XFI variants, performs MAC/ECC reset sequencing, registers an `mii_bus` from OF or ACPI firmware, and exports helper functions used by related X-Gene Ethernet code.

## Important APIs/Data Structures
`struct xgene_mdio_pdata` carries mapped MAC, MDIO, and diagnostic CSR bases, clock/device state, MDIO variant ID, optional spinlock, and the registered `mii_bus`. Exported APIs include `xgene_mdio_rd_mac()`, `xgene_mdio_wr_mac()`, `xgene_mdio_rgmii_read()`, `xgene_mdio_rgmii_write()`, and `xgene_enet_phy_register()`. The bus operations switch between RGMII MAC-management registers and XFI MIIM CSR registers.

## Control Flow
Probe gets the match data (`XGENE_MDIO_RGMII` or `XGENE_MDIO_XFI`), maps platform resource 0, derives CSR sub-block addresses, gets the OF clock when present, resets hardware via clock toggling or ACPI `_RST`, initializes ECC, and resets GMAC. It allocates a `mii_bus`, assigns the proper read/write callbacks and private data for the variant, and registers via `of_mdiobus_register()` for OF. Under ACPI it masks scanning, registers the bus, walks child ACPI devices for `phy-channel`, and registers discovered PHYs. Removal unregisters/frees the bus and disables the clock for OF devices.

## Dependencies
The driver depends on platform device matching, OF and ACPI firmware properties, clocks, MMIO accessors, phylib MDIO APIs, X-Gene register macros from `<linux/mdio/mdio-xgene.h>`, and exported Ethernet helper users. It conditionally compiles ACPI PHY registration.

## Integration Points
It supplies a firmware-enumerated MDIO bus to phylib and to X-Gene Ethernet drivers. OF children are handled by the generic OF MDIO layer, while ACPI children are attached through `phy-channel` and stored in `adev->driver_data`. Exported MAC CSR helpers allow sibling Ethernet code to share synchronized MAC register access.

## Risks
Timeout loops are short and several write paths log but do not always propagate timeout failure, especially XFI write. RGMII and MAC CSR accesses rely on a spinlock, while XFI CSR access stores an MMIO pointer directly in `bus->priv`, so users must preserve the expected private-data shape. ACPI behavior depends on `phy-channel` and `_RST` availability. Clock cleanup only applies to OF devices.

## Test/Build Signals
Build signals include OF match strings `apm,xgene-mdio-rgmii` and `apm,xgene-mdio-xfi`, ACPI IDs `APMC0D65` and `APMC0D66`, and exported symbols resolving for X-Gene Ethernet. Runtime signals include successful reset/ECC initialization, MDIO bus IDs `xgene-mii-rgmii` or `xgene-mii-xfi`, PHY registration from OF/ACPI, and `MII_MGMT read/write failed` or `XGENET_MII_MGMT read failed` logs on transaction timeouts.
