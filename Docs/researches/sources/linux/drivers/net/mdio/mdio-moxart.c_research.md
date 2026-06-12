# Research: sources/linux/drivers/net/mdio/mdio-moxart.c

## Purpose
Implements the MOXA ART Ethernet MDIO controller for RTL8201CP-style PHY access.

## Important APIs/Data Structures
`struct moxart_mdio_data` stores MMIO base. The bus exposes C22 read/write callbacks and a reset callback that scans all PHY addresses and writes `BMCR_RESET` where possible.

## Control Flow
Probe allocates a bus, initializes callbacks and PHY interrupt defaults, maps registers, registers OF PHYs, and stores driver data. Reads/writes write command bits into `REG_PHY_CTRL`, poll auto-clear bits with 10 ms sleeps, and return data or timeout. Reset loops over `PHY_MAX_ADDR` and attempts BMCR reset on responding PHYs.

## Dependencies
Depends on OF MDIO, MMIO mapping, PHY register definitions, platform devices, and delay primitives.

## Integration Points
Matched by `moxa,moxart-mdio`. OF child nodes are registered through `of_mdiobus_register`.

## Risks
Read/write polling waits up to about 50 ms per access. Reset scans all addresses, so broken buses can delay probe. The interrupt setup comments note that MAC interrupt use is aspirational and OF registration may force polling.

## Test/Build Signals
Build under `CONFIG_MDIO_MOXART`. Runtime signals include successful OF PHY registration, BMCR reset attempts during bus reset, and timeout debug logs for stuck MIIRD/MIIWR bits.
