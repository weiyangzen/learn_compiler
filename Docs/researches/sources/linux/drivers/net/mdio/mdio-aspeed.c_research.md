# Research: sources/linux/drivers/net/mdio/mdio-aspeed.c

## Purpose
Provides an ASPEED AST2600 standalone MDIO bus controller driver with clause 22 and clause 45 support.

## Important APIs/Data Structures
`struct aspeed_mdio` stores the MMIO base and optional shared reset. `aspeed_mdio_op` emits a controller command, `aspeed_mdio_get_data` reads results, and the `mii_bus` callbacks cover C22 and C45 reads/writes.

## Control Flow
Probe allocates a managed bus, maps the controller registers, deasserts reset, fills callbacks, and calls `of_mdiobus_register`. Each operation writes the FIRE command word, performs a dummy read as a read-after-write workaround, polls FIRE clear, and for reads polls DATA idle before returning `MIIRDATA`. Remove asserts reset and unregisters the bus.

## Dependencies
Depends on OF MDIO, platform MMIO, reset control, iopoll, PHYLIB, and bitfield helpers.

## Integration Points
Matched by `aspeed,ast2600-mdio`. PHY nodes are discovered through OF registration, and the bus is named `mdio-aspeed`.

## Risks
Timeouts are short, so slow hardware or clocking issues surface as failed MDIO operations. The dummy read workaround is required to avoid stale reads. Remove asserts a shared reset, which must be compatible with other hardware users.

## Test/Build Signals
Build under `CONFIG_MDIO_ASPEED`. Runtime signals include successful C22/C45 PHY discovery, no stale data on read-after-write sequences, clean reset behavior on remove, and timeout diagnostics if FIRE or IDLE never clears.
