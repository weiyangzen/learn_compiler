# Research: sources/linux/drivers/net/ethernet/apm/xgene-v2/mdio.c

## Purpose
- This file implements the v2 driver's MDIO bus operations, PHY discovery/connection, and link-adjust callback.
- It bridges PHYLIB link negotiation with MAC speed and enable state.

## Important APIs/Data Structures
- `xge_mdio_read()` and `xge_mdio_write()` implement `mii_bus` register access using MAC MII management registers.
- `xge_adjust_link()` is the PHY callback that updates `pdata->phy_speed`, reprograms MAC speed, and enables/disables MAC traffic.
- `xge_mdio_config()` allocates/registers an MDIO bus, finds/connects the first PHY, filters unsupported half-duplex modes, and initializes speed state; `xge_mdio_remove()` disconnects/unregisters/frees it.

## Control Flow
- Probe calls `xge_mdio_config()` after hardware initialization and before netdev registration.
- MDIO read/write paths program PHY and register fields, start read cycles where needed, poll `MII_MGMT_INDICATORS` for busy clear, and return timeout on failure.
- When PHYLIB reports link changes, `xge_adjust_link()` changes MAC speed and MAC enablement and prints PHY status.

## Dependencies
- Depends on `main.h`, MII management register/field constants from `mac.h`, and CSR helpers from `enet.c`.
- Uses Linux MDIO bus allocation/registration and PHYLIB connection/link-mode APIs.

## Integration Points
- The MDIO bus is stored in `pdata->mdio_bus` and removed during probe error handling and platform remove.
- A connected `ndev->phydev` is used by open/close for `phy_start()`/`phy_stop()` and by ethtool link ksettings callbacks.
- MAC speed programming is delegated to `mac.c` based on PHY-reported speed.

## Risks
- `xge_mdio_remove()` assumes `pdata->mdio_bus` is valid; error paths that call it after partial setup require careful ordering.
- The bus masks out PHY address 0 with `phy_mask = 0x1`, so hardware with PHY at address 0 would not be discovered.
- Only the first found PHY is connected, which limits multi-PHY or unusual board layouts.

## Test/Build Signals
- Runtime signals include successful `mdiobus_register()`, a found PHY, PHY status printouts on link changes, and ethtool link settings working.
- Failure logs include `MII_MGMT read failed`, `MII_MGMT write failed`, `no PHY found`, and `Could not attach to PHY`.
