# Research: sources/linux/drivers/net/mdio/mdio-hisi-femac.c

## Purpose
Provides the Hisilicon Fast Ethernet MAC MDIO bus controller driver.

## Important APIs/Data Structures
`struct hisi_femac_mdio_data` stores the enabled clock and MMIO base. Bus callbacks are `hisi_femac_mdio_read` and `hisi_femac_mdio_write`, using `MDIO_RWCTRL` and `MDIO_RO_DATA`.

## Control Flow
Probe allocates a bus, maps registers, obtains and enables the clock, registers OF PHYs, and stores the bus as platform data. Reads and writes wait for `MDIO_RW_FINISH`, write address/control bits, wait again, and return read data or completion status. Remove unregisters, disables the clock, and frees the bus.

## Dependencies
Depends on OF MDIO, platform MMIO, clocks, `readl_poll_timeout`, and PHYLIB.

## Integration Points
Matched by `hisilicon,hisi-femac-mdio`; used by HiSilicon FEMAC Ethernet designs to expose PHYs.

## Risks
The single ready bit gates all operations; if the controller never reports finish, reads/writes time out. Clock lifetime is manual and must be disabled on errors/remove.

## Test/Build Signals
Build under `CONFIG_MDIO_HISI_FEMAC`. Runtime signals include clock enable success, OF PHY registration, C22 read/write completion within the 10 ms timeout, and clock disable after unregister.
