# Research: sources/linux/drivers/net/phy/nxp-cbtx.c

## Purpose
`nxp-cbtx.c` supports the 100BASE-TX PHY embedded in the NXP SJA1110 switch. It provides basic copper PHY operation, MDIX configuration/status, link interrupts, soft reset handling for true power-down mode, and one RX error ethtool statistic.

## Important APIs/data structures
The driver table `cbtx_driver[]` matches `PHY_ID_CBTX_SJA1110`. Important callbacks are `cbtx_soft_reset()`, `cbtx_config_init()`, `cbtx_config_aneg()`, `cbtx_read_status()`, `cbtx_config_intr()`, `cbtx_handle_interrupt()`, and ethtool stats callbacks. Key registers are `CBTX_MODE_CTRL_STAT`, `CBTX_PDOWN_CTRL`, `CBTX_RX_ERR_COUNTER`, `CBTX_IRQ_STAT`, and `CBTX_IRQ_ENABLE`. MDIX is controlled with `CBTX_MODE_CTRL_STAT_AUTO_MDIX_EN` and `CBTX_MODE_CTRL_STAT_MDIX_MODE`.

## Control flow
Soft reset first clears true power-down, then delegates to `genphy_soft_reset()`. Init sets `phydev->mdix_ctrl` to auto and leaves actual programming to autoneg configuration. `cbtx_config_aneg()` programs auto/forced MDI/MDI-X mode and then calls `genphy_config_aneg()`. Status reads MDIX status from the vendor register before calling `genphy_read_status()`. Interrupt enable acknowledges pending status and enables link-down, autoneg-complete, and energy-on events; disable masks all and acknowledges. The interrupt handler reads/acks status, checks enabled bits, and triggers the phylib state machine.

## Dependencies
The file depends on Linux phylib, MII definitions, module infrastructure, and ethtool string/stat helpers. It uses standard Clause 22 `phy_read()`, `phy_write()`, `phy_set_bits()`, and `phy_clear_bits()` APIs plus generic PHY helpers.

## Integration points
The driver is registered via `module_phy_driver(cbtx_driver)` and matched through `cbtx_tbl`. MAC drivers receive normal phylib link updates and MDIX state. Ettool receives the `100btx_rx_err` statistic through `get_sset_count`, `get_strings`, and `get_stats`.

## Risks
Only three interrupt causes are enabled, so other hardware events are intentionally ignored. MDIX configuration silently returns success for unknown `mdix_ctrl` values, which may hide caller misuse. The RX error counter read maps errors to `U64_MAX`, which consumers must treat as invalid. The PHY must be brought out of true power-down before reset; failure there blocks reset.

## Test/build signals
Build signals include successful module compilation and MDIO table generation. Runtime signals include SJA1110 CBTX binding, reset from power-down, auto and forced MDIX modes, status reporting through `ethtool`, link interrupt delivery, and the RX error counter appearing in ethtool statistics.
