# Research: sources/linux/include/linux/mdio/mdio-regmap.h

## Purpose
Declares a helper for registering MDIO buses over MMIO/regmap-backed internal PHY or PCS register blocks.

## Important APIs/Data Structures
- `struct mdio_regmap_config` supplies parent device, regmap, bus name, a valid address, and autoscan behavior.
- `devm_mdio_regmap_register()` creates and device-manages an `mii_bus` from the configuration.

## Control Flow
A driver builds `mdio_regmap_config`, calls the devm registration helper, and lets MDIO/PHY code perform register accesses through regmap-backed operations. Device-managed cleanup unregisters the bus when the parent goes away.

## Dependencies
Includes `linux/phy.h` and forward-declares device/regmap. Uses `MII_BUS_ID_SIZE` for the bus name.

## Integration Points
Connects internal PHY/PCS register areas exposed by regmap to the standard MDIO bus model. Useful for SoCs where external MDIO pins are not involved.

## Risks
`valid_addr` and `autoscan` determine which MDIO addresses are usable; wrong values can hide devices or create phantom ones. Regmap width/endianness must match the hardware MDIO register layout. Devm lifetime must not outlive the regmap.

## Test/Build Signals
Build coverage comes from regmap-backed MDIO users. Runtime validation should cover managed registration, address filtering, autoscan results, read/write semantics, and cleanup on driver remove.
