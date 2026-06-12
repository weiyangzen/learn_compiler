# Research: sources/linux/drivers/net/dsa/lan9303_mdio.c

## Purpose
This file is the MDIO management-bus front end for LAN9303 and compatible LAN935x switches. It maps LAN9303 32-bit system registers onto MDIO transactions, supplies direct PHY read/write operations, and delegates switch behavior to the shared LAN9303 core.

## Important APIs/Data Structures
- `PHY_ADDR()` and `PHY_REG()` translate byte offsets into MDIO PHY/register selectors.
- `struct lan9303_mdio` stores the `mdio_device` and embedded `struct lan9303`.
- `lan9303_mdio_read()` and `lan9303_mdio_write()` implement 32-bit regmap access as two 16-bit MDIO operations under the MDIO bus lock.
- `lan9303_mdio_phy_ops` provides direct nested MDIO PHY access for user ports.
- `lan9303_mdio_regmap_config` binds the custom regmap read/write callbacks with the shared access table.
- `lan9303_mdio_of_match` matches `"smsc,lan9303-mdio"` and `"microchip,lan9354-mdio"`.

## Control Flow
The MDIO driver is registered with `mdio_module_driver()`. Probe allocates wrapper state, creates a custom regmap over the MDIO bus, stores driver data, populates `chip.dev`, selects direct MDIO PHY ops, and calls `lan9303_probe()`. Remove and shutdown retrieve driver data and call the core lifecycle hooks; shutdown clears driver data afterward.

## Dependencies
The file depends on the Linux MDIO driver model, phylib, regmap custom bus callbacks, OF matching, and the LAN9303 core header. It relies on the core for DSA registration, reset handling, switch programming, and DSA callbacks.

## Integration Points
The custom regmap makes the shared core independent of whether the chip is managed by I2C or MDIO. Direct PHY ops integrate the embedded PHYs with the DSA `.phy_read` and `.phy_write` callbacks. The wrapper binds to MDIO child nodes in device tree and exposes the common LAN9303 DSA behavior.

## Risks
The 32-bit register accesses are split into two 16-bit MDIO transactions, so locking is required to avoid interleaving. Address translation depends on LAN9303's management-register layout. MDIO errors from the low-level bus are returned directly. Matched compatibles should still be validated against the chip IDs accepted by the core.

## Test/Build Signals
Build coverage should include the MDIO driver and the shared LAN9303 core. Runtime signals include successful MDIO regmap initialization, the `"LAN9303 MDIO driver loaded successfully"` log, correct 32-bit register reads, successful PHY access on ports 1 and 2, and DSA switch registration.
