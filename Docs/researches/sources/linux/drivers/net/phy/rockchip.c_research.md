# Research: sources/linux/drivers/net/phy/rockchip.c

## Purpose
This file implements the Rockchip integrated Ethernet PHY driver. It provides analog tuning, Auto-MDIX policy, link-change reinitialization, and resume-time restoration for the internal EPHY identified by `INTERNAL_EPHY_ID`.

## Important APIs and data structures
The file registers a single `struct phy_driver` entry named `Rockchip integrated EPHY`. Its important callbacks are `config_init`, `config_aneg`, `link_change_notify`, `soft_reset`, `suspend`, and `resume`.

Important helpers are `rockchip_init_tstmode()`, `rockchip_close_tstmode()`, `rockchip_integrated_phy_analog_init()`, `rockchip_integrated_phy_config_init()`, `rockchip_set_polarity()`, `rockchip_config_aneg()`, and `rockchip_phy_resume()`.

## Control flow
Initialization disables automatic MDIX in `MII_INTERNAL_CTRL_STATUS`, then enters the test-mode register bank to write analog transmit amplitude tuning through `SMI_ADDR_TSTWRITE` and `SMI_ADDR_TSTCNTL`. Link-change notification reruns analog initialization when the PHY is running at 100 Mbps because mode changes can reset DSP/AFE registers.

Autonegotiation first applies the requested MDI/MDI-X mode from `phydev->mdix`: forced MDI clears `MII_MDIX_EN`, forced MDI-X sets it, and auto/invalid leaves the current value. It then delegates to `genphy_config_aneg()`. Resume delegates to `genphy_resume()` and repeats integrated PHY configuration.

## Dependencies
The driver depends on Linux phylib, MII constants, ethtool MDI/MDI-X definitions, module infrastructure, and generic PHY reset/suspend/resume/autoneg helpers.

## Integration points
It integrates with the MDIO bus through `module_phy_driver()` and `MODULE_DEVICE_TABLE(mdio, ...)`. It exposes MDI/MDI-X behavior through phylib state fields and uses `link_change_notify` to keep board-level analog tuning active after link-speed transitions.

## Risks
The test-mode sequence and analog register values are hardware-specific and order-sensitive. Disabling auto-MDIX is a board workaround and can affect cabling flexibility. The link-change callback only reapplies tuning for 100 Mbps running links, so new speed modes or alternate hardware revisions may need additional handling.

## Test and build signals
Build signals are successful compilation of the PHY driver with phylib. Runtime signals include successful MDIO match on `0x1234d400/0xfffffff0`, stable link at 10/100 Mbps, correct forced MDI/MDI-X behavior via ethtool, no analog-init errors in logs during 10-to-100 transitions, and correct resume behavior after suspend.
