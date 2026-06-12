# Research: sources/linux/drivers/net/phy/davicom.c

## Purpose

This file is the Davicom DM9161/DM9131 PHY driver. It initializes DM9161 interface mode and 10BASE-T settings, isolates the PHY around autonegotiation setup, and handles link/speed/duplex interrupts.

## Important APIs/Data Structures

- `MII_DM9161_SCR` configures DM9161 system control, including RMII mode.
- `MII_DM9161_INTR` contains pending, mask, and change bits for duplex, speed, and link.
- `MII_DM9161_10BTCSR` is restored to the driver default value during init.
- `dm91xx_driver[]` registers DM9161E, DM9161B/C, DM9161A, and DM9131 IDs.

## Control Flow

- `dm9161_config_init()` isolates the PHY, selects MII or RMII SCR value based on `phydev->interface`, writes 10BT defaults, then reconnects the PHY with autonegotiation enabled.
- `dm9161_config_aneg()` isolates the PHY before calling `genphy_config_aneg()`.
- Interrupt enable acknowledges current status and clears stop/mask bits; interrupt disable sets stop/mask bits and acknowledges status.
- `dm9161_handle_interrupt()` reads the interrupt register and triggers the phylib state machine when link, speed, or duplex change bits are present.
- DM9131 only registers interrupt callbacks, while DM9161 variants also use init and autoneg callbacks.

## Dependencies

- Linux phylib, MII definitions, interrupt types, and module infrastructure.
- Standard Clause 22 MDIO register access through `phy_read()` and `phy_write()`.

## Integration Points

- phylib binds through the MDIO device table and driver array.
- MAC interface configuration is taken from `phydev->interface`, accepting only MII and RMII for DM9161 init.
- Generic phylib handles status and most autonegotiation behavior after the Davicom-specific isolation and register programming.

## Risks

- Unsupported interface modes return `-EINVAL`, so board descriptions must select MII or RMII correctly.
- The init path forces `BMCR_ANENABLE` after reconnecting; fixed-link or forced-mode users may need special handling outside this driver.
- Interrupt mask names are easy to misread because enable behavior is implemented by clearing `MII_DM9161_INTR_STOP`.

## Test/Build Signals

- Build signal: module and MDIO aliases should generate for all four IDs.
- Init signal: MII and RMII board configurations should write different SCR values and complete without errors.
- Interrupt signal: link, speed, and duplex changes should trigger `phy_trigger_machine()`; unrelated pending bits should return `IRQ_NONE`.
