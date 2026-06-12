# Research: sources/linux/drivers/net/ethernet/freescale/fs_enet/mii-fec.c

## Purpose
Provides an MDIO bus driver using FEC MII management registers for fs_enet/FEC platforms.

## Important APIs/data structures
`struct fec_info` stores the mapped FEC register base and calculated MII speed divider. `fs_enet_fec_mii_read()` and `fs_enet_fec_mii_write()` implement `mii_bus` operations using `fec_mii_data`, `fec_ievent`, and FEC MII command encodings.

## Control flow
Probe allocates an MDIO bus and `fec_info`, maps the FEC registers, computes an MII clock divider from platform bus frequency or processor frequency, enables MII mode and Ethernet pinmux/control bits, clears the MII event, programs `fec_mii_speed`, then registers the bus from device tree. Reads/writes issue a command with PHY/register address and poll up to `FEC_MII_LOOPS` for the `FEC_ENET_MII` event. Remove unregisters, unmaps, frees private data, and frees the bus.

## Dependencies
Depends on `fs_enet.h`, `fec.h`, Linux MDIO/OF/platform APIs, and optionally MPC512x bus frequency support.

## Integration points
Registers MDIO buses for `fsl,pq1-fec-mdio` and optionally `fsl,mpc5121-fec-mdio`. `mac-fec.c` reads `mii_speed` from the PHY device's MDIO bus private data during FEC restart.

## Risks
The read/write routines use `BUG_ON()` if MII mode is not enabled, making misordered setup fatal. Write returns success even if the poll loop times out. Clock divider saturation logs an error but still proceeds at max divider.

## Test/build signals
Runtime signals include successful `of_mdiobus_register()`, MII read/write completion events, and FEC MAC restart programming the same `mii_speed` value.
