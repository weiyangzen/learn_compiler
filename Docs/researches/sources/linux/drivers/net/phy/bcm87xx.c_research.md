# Research: sources/linux/drivers/net/phy/bcm87xx.c

## Purpose

This file supports Broadcom BCM8706 and BCM8727 10G Clause 45 PHYs. It provides optional device-tree register initialization, fixed 10G link status reporting, FEC feature advertisement, and LASI interrupt handling.

## Important APIs/Data Structures

- `bcm87xx_of_reg_init()` parses the `broadcom,c45-reg-init` property as `<devid reg mask value>` tuples and writes C45 registers.
- `bcm87xx_read_status()` checks PMA/PMD RX signal detect, 10GBASE-R PCS status, and PHYXS lane status before reporting 10G full-duplex link.
- `bcm87xx_config_intr()` toggles LASI interrupt enable in PCS register `BCM87XX_LASI_CONTROL`.
- `bcm87xx_match_phy_device()` matches against `phydev->c45_ids.device_ids[4]`.

## Control Flow

- Config init consists of optional OF-driven register writes; no generic autoneg setup is performed.
- Autonegotiation explicitly returns `-EINVAL`, reflecting a fixed 10GBASE-R style PHY path.
- Status read must pass three hardware conditions: PMD signal detect, PCS link, and XGXS lane status. Failure in any condition reports link down without changing speed/duplex to 10G.
- Interrupt configuration reads and optionally acknowledges LASI status before enabling or after disabling LASI.
- The interrupt handler reads LASI status, returns `IRQ_NONE` for no event, and triggers the phylib state machine for nonzero status.

## Dependencies

- Linux phylib Clause 45 accessors and optional OF MDIO support.
- Device-tree property parsing via `<linux/of.h>` when `CONFIG_OF_MDIO` is enabled.

## Integration Points

- Registered through `module_phy_driver()` for BCM8706 and BCM8727.
- Device-tree board files can apply PHY-specific initialization without adding code by using `broadcom,c45-reg-init`.
- MAC drivers receive fixed 10G full-duplex link state through phylib.

## Risks

- The interrupt handler reads `BCM87XX_LASI_STATUS` with `phy_read()` rather than `phy_read_mmd()` used elsewhere; changes should verify the intended address space.
- Device-tree init tuples can overwrite arbitrary C45 registers; malformed masks or values can make the PHY unresponsive.
- Autoneg is unsupported, so consumers expecting normal negotiated capabilities may need MAC-side fixed-link handling.

## Test/Build Signals

- Build signal: the OF path must compile both with and without `CONFIG_OF_MDIO`.
- Runtime signal: link up requires all three status checks to pass and should report `SPEED_10000` and full duplex.
- Interrupt signal: LASI events should trigger `phy_trigger_machine()` and no-event status should return `IRQ_NONE`.
