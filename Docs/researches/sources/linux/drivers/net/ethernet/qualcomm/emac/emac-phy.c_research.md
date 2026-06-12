# Research: sources/linux/drivers/net/ethernet/qualcomm/emac/emac-phy.c

## Purpose
This file implements the EMAC MDIO bus operations and external PHY discovery. It provides register-level MDIO read/write functions and `emac_phy_config()` to allocate, register, and bind an MDIO bus and PHY device for either ACPI or device-tree platforms.

## Important APIs and Data Structures
- `emac_mdio_read()` programs PHY address and MDIO control fields, starts an MDIO read, polls for completion, and returns 16-bit data or `-EIO`.
- `emac_mdio_write()` programs PHY address, register number, data, and start bit, then polls for completion.
- `emac_phy_config()` allocates a managed `mii_bus`, fills its read/write callbacks, registers it with either `mdiobus_register()` or `of_mdiobus_register()`, and stores the selected `phy_device` in `adpt->phydev`.
- Register constants describe `EMAC_MDIO_CTRL`, `EMAC_PHY_STS`, MDIO busy/start/data/register fields, and PHY address fields.

## Control Flow
MDIO transactions first update `EMAC_PHY_STS` with the target PHY address, then write `EMAC_MDIO_CTRL` with preamble, clock selection, register address, data for writes, and start/read bits. `readl_poll_timeout()` waits until `MDIO_START` and `MDIO_BUSY` clear. PHY configuration builds the bus, registers it, then uses ACPI property `phy-channel` when present, falls back to the first PHY on ACPI systems, or resolves the `phy-handle` phandle on device-tree systems.

## Dependencies
The file depends on OF MDIO, PHYLIB, I/O polling, ACPI property helpers, and EMAC register update helpers from `emac.h`. It uses `devm_mdiobus_alloc()` for bus allocation but manually unregisters the bus on PHY discovery failure.

## Integration Points
The main EMAC probe path calls `emac_phy_config()` before MAC bring-up. `emac-mac.c` later connects the discovered `adpt->phydev` to the netdev using `phy_connect_direct()` and link adjustment callbacks. The `mii_bus` callbacks are the hardware access layer used by PHYLIB.

## Risks
Incorrect MDIO clock or timeout values can make PHY access unreliable. ACPI and DT paths intentionally differ in how they acquire a PHY reference; the ACPI path manually increments the PHY device reference to match OF behavior. If no PHY is found after bus registration, the code unregisters the bus and returns `-ENODEV`.

## Test and Build Signals
Runtime signals include successful MDIO bus registration, successful PHY discovery from `phy-channel` or `phy-handle`, readable PHY registers, link status updates once `emac_mac_up()` connects the PHY, and clean error handling when the PHY is missing. Build signals include availability of OF MDIO, PHY, polling, and ACPI APIs under the EMAC configuration.
