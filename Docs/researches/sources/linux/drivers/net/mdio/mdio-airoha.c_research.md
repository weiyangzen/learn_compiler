# Research: sources/linux/drivers/net/mdio/mdio-airoha.c

## Purpose
Implements the Airoha AN7583 MDIO controller as an OF-registered `mii_bus` supporting both clause 22 and clause 45 transactions.

## Important APIs/Data Structures
`struct airoha_mdio_data` stores the syscon regmap, register base address, clock, and reset. Bus callbacks are `airoha_mdio_read/write` and `airoha_mdio_cl45_read/write`; probe uses `devm_mdiobus_alloc_size` and `devm_of_mdiobus_register`.

## Control Flow
Probe reads the register offset from `reg`, obtains the parent syscon regmap, enables the clock, deasserts reset, configures callbacks, applies optional `clock-frequency`, and registers the bus. C22 transactions write a command word and poll busy clear. C45 accesses first issue an address phase, then read/write phase. Reads reset the MDIO block before access to work around stale data from unconnected PHYs.

## Dependencies
Depends on OF MDIO, syscon/regmap, clocks, reset controls, bitfield helpers, and platform device probing.

## Integration Points
Matched by `airoha,an7583-mdio`; child PHYs are populated by `devm_of_mdiobus_register`. It expects its MDIO register to live in a parent syscon node rather than a private MMIO mapping.

## Risks
The read-side reset workaround is hardware-specific and can affect timing or concurrent assumptions. The driver trusts the `reg` property as an offset into the parent regmap. Clock rate programming must fit hardware expectations.

## Test/Build Signals
Build under `CONFIG_MDIO_AIROHA`. Runtime signals include successful reset/clock acquisition, OF PHY registration, C22/C45 read/write completion within the 100 ms poll window, and no stale values when scanning absent PHY addresses.
