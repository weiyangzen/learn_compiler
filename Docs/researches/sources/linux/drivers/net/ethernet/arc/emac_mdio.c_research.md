# Research: sources/linux/drivers/net/ethernet/arc/emac_mdio.c

## Purpose
This file implements the MDIO bus support for the ARC EMAC driver. It exposes PHY register read/write/reset operations through a Linux `mii_bus`, then registers that bus from device tree so the core ARC EMAC driver can attach to an external PHY.

## Important APIs/Data Structures
- `arc_mdio_probe()` allocates and registers a `struct mii_bus`.
- `arc_mdio_remove()` unregisters and frees the bus.
- `arc_mdio_read()` and `arc_mdio_write()` implement C22 PHY access by programming the EMAC `R_MDIO` register and waiting for `R_STATUS` `MDIO_MASK`.
- `arc_mdio_reset()` optionally toggles `priv->bus_data.reset_gpio`.
- `struct arc_emac_priv` supplies register access, device pointer, bus storage, and `arc_emac_mdio_bus_data`.

## Control Flow
Probe allocates a bus, fills callbacks, obtains optional `phy-reset` GPIO and reset duration, chooses an `mdio` child node or the EMAC node for backward compatibility, then calls `of_mdiobus_register()`. Reads and writes program an encoded command into `R_MDIO`; `arc_mdio_complete_wait()` polls up to about one second, acknowledges the completion flag by writing `R_STATUS`, and returns timeout on failure. Remove unregisters and frees the bus.

## Dependencies
The file depends on `emac.h` for private state, register IDs, and `arc_reg_get/set()`. It uses Linux MDIO and OF MDIO APIs, platform device types, sleepable GPIO descriptors, and `msleep()`.

## Integration Points
This is called by the ARC EMAC platform driver during MAC initialization. Device tree integration is via an optional `mdio` child node plus optional `phy-reset-gpios`/`phy-reset-duration`-style properties exposed through `devm_gpiod_get_optional()` and `of_property_read_u32()`.

## Risks
Timeout behavior is coarse: 40 sleeps of 25 ms can delay failure paths. `bus->id` is set to the constant bus name, so systems with multiple ARC EMAC instances may depend on parent device scoping to avoid identification ambiguity. The reset duration clamp sets values over 1000 ms to `1`, which may surprise boards with invalid but intended large delays.

## Test/Build Signals
Build coverage comes from compiling the ARC EMAC driver with OF MDIO and GPIOLIB support. Runtime signals are successful MDIO bus registration, PHY discovery from the selected DT node, and absence of `-ETIMEDOUT` from PHY reads/writes.
