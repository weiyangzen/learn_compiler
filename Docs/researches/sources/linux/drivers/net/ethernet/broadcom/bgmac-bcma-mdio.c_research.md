# Research: sources/linux/drivers/net/ethernet/broadcom/bgmac-bcma-mdio.c

## Purpose
This file implements MDIO bus support for the Broadcom GMAC driver when the MAC is attached through BCMA. It translates Linux `mii_bus` operations into BCMA GMAC PHY access register transactions and provides chipset-specific PHY initialization and reset handling.

## Important APIs/Data Structures
- `bcma_mdio_mii_register()` allocates and registers an MDIO bus for a `struct bgmac`.
- `bcma_mdio_mii_unregister()` unregisters and frees that bus.
- `bcma_mdio_phy_read()` and `bcma_mdio_phy_write()` perform register-level PHY reads and writes.
- `bcma_mdio_phy_reset()` resets the selected PHY and calls `bcma_mdio_phy_init()`.
- `bcma_mdio_wait_value()` polls BCMA registers until a transaction completes.

## Control Flow
BCMA probe code calls `bcma_mdio_mii_register()` when a real MDIO bus is needed. Registration fills `mii_bus` fields, wires read/write/reset callbacks, optionally registers a child `mdio` device-tree node, and masks all PHY addresses except the configured one. Read/write operations program PHY control and access registers, wait for the start bit to clear, and return data or timeout status. Reset writes `BMCR_RESET`, verifies it cleared, then applies legacy chipset initialization or delegates to phylib initialization.

## Dependencies
- Depends on BCMA register accessors and BCMA GMAC common-core constants.
- Depends on phylib and MDIO APIs such as `mdiobus_alloc()`, `of_mdiobus_register()`, `mdiobus_unregister()`, and `phy_init_hw()`.
- Depends on `bgmac.h` for register masks, `struct bgmac`, exported prototypes, and PHY address constants.
- Uses Broadcom PHY identifiers and MII BMCR definitions.

## Integration Points
- Exported with `EXPORT_SYMBOL_GPL()` for use by `bgmac-bcma.c`.
- Registers a Linux MDIO bus that phylib can scan and use when the BCMA GMAC driver connects its netdevice to a PHY.
- Supports BCM4706 by routing PHY accesses through the GMAC common core rather than the MAC core.

## Risks
- PHY transaction completion is timeout based; wrong register selection or missing clocks causes 0xffff reads or `-ETIMEDOUT` writes.
- Legacy chip-specific initialization writes undocumented PHY pages across multiple addresses and is hardware-sensitive.
- The `BUILD_BUG_ON()` checks enforce register-layout assumptions; changing definitions without matching BCMA constants will fail builds.
- `phy_mask` only leaves the configured PHY visible, so an incorrect `phyaddr` prevents discovery.

## Test/Build Signals
- Build coverage requires BCMA, phylib, OF MDIO, and `bgmac.h`.
- Runtime signals include successful MDIO bus registration, PHY reset completion, no "Timeout waiting" messages, and successful PHY connection from the BCMA driver.
