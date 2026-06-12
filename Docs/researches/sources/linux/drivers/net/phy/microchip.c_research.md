# Research: sources/linux/drivers/net/phy/microchip.c

## Purpose

`microchip.c` implements a Microchip PHY driver for LAN88xx devices and LAN937x TX PHYs. The LAN88xx side handles initialization errata, token-ring register programming, downshift tuning, WOL-aware suspend, MDIX selection, LED mode device-tree setup, and link-change workarounds. The LAN937x TX side provides MDIX configuration and status reporting around generic autonegotiation.

## Important APIs/Data Structures

- `struct lan88xx_priv` stores chip ID, chip revision, WOL options, and the cached downshift count.
- `lan88xx_read_page()` and `lan88xx_write_page()` implement phylib page callbacks through `LAN88XX_EXT_PAGE_ACCESS`.
- `lan88xx_TR_reg_set()` writes 24-bit token-ring data through the LAN88xx extended TR page while preserving the previous page.
- `lan88xx_config_TR_regs()` applies a sequence of DSP/EEE tuning values through `lan88xx_TR_reg_set()`.
- `lan88xx_get_downshift()`, `lan88xx_set_downshift()`, `lan88xx_get_tunable()`, and `lan88xx_set_tunable()` implement `ETHTOOL_PHY_DOWNSHIFT`.
- `lan88xx_probe()` allocates private state, programs optional `microchip,led-modes`, and reads MMD chip ID/revision.
- `lan88xx_config_init()`, `lan88xx_config_aneg()`, and `lan88xx_link_change_notify()` perform initialization, MDIX setup, and link-change workarounds.
- `lan937x_tx_set_mdix()`, `lan937x_tx_read_mdix_status()`, `lan937x_tx_config_aneg()`, and `lan937x_tx_read_status()` handle LAN937x TX MDIX behavior.

## Control Flow

When a LAN88xx PHY matches, `lan88xx_probe()` allocates and initializes `phydev->priv`; optional LED modes are read from device tree and written before chip identity is cached. `lan88xx_config_init()` enables zero-detect delay, applies token-ring tuning, and restores the cached downshift setting. Autonegotiation calls first program MDIX mode and then delegate to `genphy_config_aneg()`. On link-down notification, the driver may reinitialize hardware and restart autonegotiation to refresh `MII_LPA`, and it applies a forced-100M workaround by temporarily setting 10M before 100M. Suspend skips `genphy_suspend()` when WOL options are present.

For LAN937x TX, autonegotiation first writes the requested MDIX mode into `LAN937X_MODE_CTRL_STATUS_REG`, then calls `genphy_config_aneg()`. Status reads run `genphy_read_status()` followed by MDIX status decoding from the same control/status register.

## Dependencies

The file depends on phylib, MII definitions, Microchip PHY register definitions from `linux/microchipphy.h`, delay helpers, device-tree property readers, and `dt-bindings/net/microchip-lan78xx.h` LED mode constants. It uses generic PHY suspend/resume/reset/autoneg/status helpers and ethtool tunable IDs.

## Integration Points

`microchip_phy_driver[]` registers a LAN88xx entry with a broad mask for LAN7800/LAN7850 integrated PHYs and a LAN937x TX entry matched by model. LAN88xx integrates with ethtool through downshift tunables and WOL setting, with device tree through `microchip,led-modes`, and with phylib through page, config, autoneg, suspend/resume, and link-change callbacks. LAN937x TX integrates only the MDIX-specific config/status pieces with generic PHY operation.

## Risks

`lan88xx_TR_reg_set()` must restore the saved page on every error path; errors are warned but many `lan88xx_config_TR_regs()` failures are non-fatal after logging, so tuning may be partially applied. `lan88xx_suspend()` assumes `phydev->priv` is present and only avoids powerdown based on cached WOL options. The link-change workaround calls `phy_init_hw()` and `_phy_start_aneg()` from notification context; regressions here could cause repeated resets on unstable links. LED mode property validation rejects values above 15 and overlong arrays, so device-tree compatibility matters. LAN937x reports MDIX status as invalid in auto mode because the hardware does not expose resolved status.

## Test/Build Signals

Build signals include successful compilation with Microchip PHY and LAN78xx binding headers. Runtime signals include successful probe allocation, valid optional LED mode programming, successful token-ring write completion after the required sleep, ethtool downshift get/set behavior for disabled/default/2-5 retry counts, WOL suspend behavior that leaves the PHY powered when requested, and LAN937x MDIX control/status behavior across MDI, MDIX, and auto modes.
