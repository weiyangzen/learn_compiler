# Research: sources/linux/drivers/net/ethernet/hisilicon/hns_mdio.c

## Purpose
`hns_mdio.c` implements the Hisilicon HNS MDIO platform driver. It registers an `mii_bus` that can perform Clause 22 and Clause 45 PHY register accesses through memory-mapped MDIO registers, with reset support through either device-tree syscon registers or ACPI `_RST`.

## Important APIs/data structures
The central private object is `struct hns_mdio_device`, containing the MDIO register base, optional sub-control `regmap`, and sub-control register offsets in `struct hns_mdio_sc_reg`. The bus methods are `hns_mdio_read_c22()`, `hns_mdio_write_c22()`, `hns_mdio_read_c45()`, `hns_mdio_write_c45()`, and `hns_mdio_reset()`. Register helpers abstract MMIO reads/writes and bitfield operations.

## Control flow
Probe allocates private state and an `mii_bus`, maps the MDIO MMIO resource, assigns read/write/reset callbacks, parses optional DT `subctrl-vbase` reset/clock registers, and registers the bus through `of_mdiobus_register()` or `mdiobus_register()` for ACPI. C22 access waits for the command register to become idle, writes command/data fields, starts the operation, and for reads waits again before checking status and returning data. C45 access first writes the target register address, waits, then issues a data read/write command. Reset sequences assert reset, disable clock, deassert reset, and enable clock for DT, or evaluate ACPI `_RST`.

## Dependencies
The driver depends on Linux MDIO/PHY APIs, platform device resources, OF/ACPI firmware descriptions, syscon/regmap for DT reset control, and MMIO helpers. It declares OF compatibles `hisilicon,mdio` and `hisilicon,hns-mdio`, plus ACPI ID `HISI0141`.

## Integration points
Registered PHY devices use this `mii_bus` for PHY register access. Device tree systems can provide child PHY nodes and syscon reset controls. ACPI systems register a polling MDIO bus with all PHYs masked from auto-probing unless higher-level firmware describes them.

## Risks
Busy-wait loops use `MDIO_TIMEOUT` without sleeping, so long hardware stalls can burn CPU. Incorrect DT `subctrl-vbase` arguments can break reset or clock sequencing. C45 operations require strict address phase ordering. ACPI setup masks PHY auto-probing, so platform integration must ensure PHY discovery is handled elsewhere.

## Test/build signals
Build signals are successful platform driver compilation with OF and ACPI match tables. Runtime signals include probe success, registered MDIO bus, successful PHY reads/writes, no `MDIO bus is busy` or reset failure logs, and working link management by consumers of the registered PHYs.
