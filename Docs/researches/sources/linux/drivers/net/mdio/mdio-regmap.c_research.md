# Research: sources/linux/drivers/net/mdio/mdio-regmap.c

## Purpose
Provides a library for exposing regmap-backed internal PHY/PCS register blocks as a virtual clause 22 MDIO bus.

## Important APIs/Data Structures
Exports `devm_mdio_regmap_register`. `struct mdio_regmap_priv` stores the regmap and the only valid PHY address. It consumes `struct mdio_regmap_config` from `linux/mdio/mdio-regmap.h`.

## Control Flow
Registration validates `config->parent`, allocates a managed bus, stores regmap and valid address, sets C22 callbacks, sets `phy_mask` based on autoscan, and registers the bus with `devm_mdiobus_register`. Reads/writes reject any address other than `valid_addr`, then call `regmap_read` or `regmap_write` using the MDIO register number as the regmap offset.

## Dependencies
Depends on regmap, PHYLIB/MDIO bus APIs, and callers that provide a correctly configured regmap.

## Integration Points
Used by drivers for PHY-like devices not sitting on a physical MDIO bus. It provides a standard `mii_bus` interface so PHY drivers can operate over memory-mapped, SPI, or other regmap transports.

## Risks
Only C22 access is implemented. Address filtering is strict; wrong `valid_addr` yields `-ENODEV`. Regmap width/stride/cache policy must be correct in the caller.

## Test/Build Signals
Build under `CONFIG_MDIO_REGMAP`. Runtime signals include successful managed bus registration, autoscan finding only `valid_addr` when enabled, and correct regmap read/write offsets during PHY driver access.
