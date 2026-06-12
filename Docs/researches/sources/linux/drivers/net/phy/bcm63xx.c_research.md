# Research: sources/linux/drivers/net/phy/bcm63xx.c

## Purpose

This file is a compact phylib driver for Broadcom 63xx SoC integrated PHYs. It initializes the PHY's interrupt register, advertises pause support, and provides interrupt mask/unmask handling for link, speed, and duplex changes.

## Important APIs/Data Structures

- `MII_BCM63XX_IR` is the PHY interrupt register, with bits for global enable, global mask, link, speed, and duplex events.
- `bcm63xx_config_init()` sets up supported link modes and programs the interrupt register defaults.
- `bcm63xx_config_intr()` enables or disables interrupts according to `phydev->interrupts`.
- `bcm63xx_driver[]` registers two PHY IDs for the same internal PHY with different OUIs.

## Control Flow

- During `.config_init`, the driver sets pause support, masks interrupts globally, and then writes the event mask so link/speed/duplex changes are unmasked internally.
- When phylib enables interrupts, `bcm63xx_config_intr()` first acknowledges pending events using `bcm_phy_ack_intr()`, clears the global mask bit, and writes the register back.
- When disabling interrupts, it sets the global mask bit, writes it, and then acknowledges any pending interrupt.
- Interrupt dispatch is delegated to the shared Broadcom `bcm_phy_handle_interrupt()` helper.

## Dependencies

- Linux module and phylib APIs.
- `bcm-phy-lib.h` for shared Broadcom interrupt acknowledgment and handling.

## Integration Points

- Registered through `module_phy_driver()` and matched via the MDIO device table.
- Intended for internal SoC PHYs, indicated by `PHY_IS_INTERNAL`.
- Works with phylib's generic link-state and autonegotiation handling; the file only customizes init and interrupt plumbing.

## Risks

- The interrupt register uses inverted mask-style fields; changing the mask composition can unintentionally suppress link state changes.
- Pause support is adjusted manually because the ASYM_PAUSE bit is marked read-only; feature changes should not assume normal generic advertisement behavior.
- Both registered IDs share the same callbacks, so any model-specific quirk would need explicit identification before adding.

## Test/Build Signals

- Build signal: successful module build with `bcm_phy_ack_intr()` and `bcm_phy_handle_interrupt()` available.
- Runtime signal: link, speed, and duplex changes should trigger phylib state-machine updates when interrupts are enabled.
- Probe signal: either `0x00406000` or `0x002bdc00` masked IDs should bind to the same driver behavior.
