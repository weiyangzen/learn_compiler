# Research: sources/linux/drivers/net/mdio/mdio-sun4i.c

## Purpose
Implements the Allwinner sun4i EMAC MDIO interface as a clause 22 MDIO bus driver.

## Important APIs/Data Structures
`struct sun4i_mdio_data` stores MMIO base and optional PHY regulator. Bus callbacks are `sun4i_mdio_read` and `sun4i_mdio_write`, using EMAC MAC MDIO command/address/data/status registers.

## Control Flow
Probe allocates a bus, maps registers, obtains and enables optional `phy` regulator, registers OF PHYs, and stores the bus. Reads write address/register, assert command, wait for busy clear with a jiffies timeout, deassert command, and read data. Writes follow the same wait/deassert sequence and then write data. Remove unregisters, disables the regulator, and frees the bus.

## Dependencies
Depends on OF MDIO, platform MMIO, optional regulator framework, PHYLIB, jiffies/time helpers, and sleep delays.

## Integration Points
Matched by `allwinner,sun4i-a10-mdio` and deprecated `allwinner,sun4i-mdio`. Used by Allwinner EMAC platforms to expose PHYs.

## Risks
The write sequence waits on the read-busy indication before writing data, matching the hardware's expected flow but worth regression testing. Optional regulator deferral must be handled correctly. Operations can sleep up to 100 ms on timeout.

## Test/Build Signals
Build under `CONFIG_MDIO_SUN4I`. Runtime signals include regulator enable/disable, OF PHY discovery, successful C22 reads/writes, and `-ETIMEDOUT` when the busy bit remains set.
