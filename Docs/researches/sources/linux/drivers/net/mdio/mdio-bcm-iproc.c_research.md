# Research: sources/linux/drivers/net/mdio/mdio-bcm-iproc.c

## Purpose
Implements the Broadcom iProc MDIO bus controller for clause 22 PHY access.

## Important APIs/Data Structures
`struct iproc_mdio_priv` stores `struct mii_bus *` and MMIO base. Core callbacks are `iproc_mdio_read`, `iproc_mdio_write`, `iproc_mdio_wait_for_idle`, and `iproc_mdio_config_clk`.

## Control Flow
Probe maps registers, allocates a bus, installs C22 read/write callbacks, configures the MDIO clock divisor/preamble, registers child PHYs with `of_mdiobus_register`, and stores driver data. Reads/writes wait for idle, compose `MII_DATA_OFFSET` commands, issue them, wait again, and return data or zero. Resume restores clock configuration.

## Dependencies
Depends on OF MDIO, MMIO accessors, platform devices, delay polling, and optional PM sleep support.

## Integration Points
Matched by `brcm,iproc-mdio`; used by Broadcom iProc SoC Ethernet designs to expose PHYs to PHYLIB.

## Risks
The busy wait loops for up to roughly one second, so a wedged controller can delay callers. Only clause 22 callbacks are provided. Clock configuration is fixed to `IPROC_GPHY_MDCDIV` and must match the SoC block.

## Test/Build Signals
Build under `CONFIG_MDIO_BCM_IPROC`. Runtime signals include registered OF PHYs, successful C22 reads/writes, restored access after resume, and timeout errors when the busy bit remains set.
