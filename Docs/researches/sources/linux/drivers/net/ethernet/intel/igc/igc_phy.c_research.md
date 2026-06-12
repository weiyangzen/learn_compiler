# Research: sources/linux/drivers/net/ethernet/intel/igc/igc_phy.c

## Purpose

`igc_phy.c` implements copper PHY management for the igc driver. It covers PHY reset coordination, identity reads, link polling, autonegotiation advertisement setup, PHY power control, MDIC/XMDIO register access, GPY register routing, and gPHY firmware-version reading.

## Important APIs/data structures

- `struct igc_hw` carries the MAC/PHY/NVM state and MMIO access context.
- `struct igc_phy_info` is accessed as `hw->phy` and provides `addr`, `id`, `revision`, `autoneg_mask`, `autoneg_advertised`, `autoneg_wait_to_complete`, `speed_downgraded`, `reset_delay_us`, and `ops`.
- `igc_check_reset_block()` reads `IGC_MANC` and returns `IGC_ERR_BLK_PHY_RESET` if firmware blocks reset.
- `igc_get_phy_id()` reads `PHY_ID1` and `PHY_ID2`, composing `phy->id` and `phy->revision`.
- `igc_phy_has_link()` polls `PHY_STATUS`, reading twice to handle sticky link bits.
- `igc_power_up_phy_copper()` and `igc_power_down_phy_copper()` clear/set `MII_CR_POWER_DOWN` in `PHY_CONTROL`.
- `igc_phy_hw_reset()` toggles `IGC_CTRL_PHY_RST`, waits for `IGC_PHY_RST_COMP` in `IGC_I225_PHPM`, and uses `phy->ops.acquire/release`.
- `igc_setup_copper_link()` drives autonegotiation and post-link flow-control/collision configuration.
- `igc_read_phy_reg_gpy()` and `igc_write_phy_reg_gpy()` choose MDIC access for base registers and XMDIO access for MMD-qualified GPY offsets.
- `igc_read_phy_fw_version()` reads `IGC_GPHY_VERSION`.

## Control flow

Reset starts with `igc_check_reset_block()`. If reset is not blocked, `igc_phy_hw_reset()` acquires the PHY semaphore, asserts and deasserts `IGC_CTRL_PHY_RST`, waits for completion in `IGC_I225_PHPM`, then releases the semaphore. A blocked reset is treated as non-fatal and returns success without toggling the PHY.

Copper link setup begins in `igc_setup_copper_link()`, which calls `igc_copper_link_autoneg()`. That function masks `phy->autoneg_advertised` with `phy->autoneg_mask`, defaults to full advertised capability if the result is zero, programs advertisement through `igc_phy_setup_autoneg()`, restarts autonegotiation in `PHY_CONTROL`, optionally waits with `igc_wait_autoneg()`, and marks `hw->mac.get_link_status` true. `igc_setup_copper_link()` then polls link with `igc_phy_has_link()` and, on success, configures collision distance and flow control after link up.

Register access has two paths. Plain PHY registers use `igc_read_phy_reg_mdic()` and `igc_write_phy_reg_mdic()`, which program `IGC_MDIC`, poll `IGC_MDIC_READY`, and fail on `IGC_MDIC_ERROR`. MMD/XMDIO access uses `__igc_access_xmdio_reg()` by writing `IGC_MMDAC` and `IGC_MMDAAD` to select device/address/data phases. The public GPY helpers inspect `GPY_MMD_MASK`; no MMD device address means acquire semaphore and use MDIC, while nonzero MMD uses XMDIO.

## Dependencies

- Includes `<linux/bitfield.h>` for `FIELD_GET`.
- Includes `igc_phy.h`, which pulls in MAC/hardware definitions.
- Uses hardware access macros `rd32()`, `wr32()`, and `wrfl()`.
- Uses Linux delay primitives: `udelay`, `mdelay`, `msleep`, and `usleep_range`.
- Calls shared MAC/link helpers `igc_config_collision_dist()` and `igc_config_fc_after_link_up()`.
- Relies on MII/PHY constants such as `PHY_CONTROL`, `PHY_STATUS`, `PHY_AUTONEG_ADV`, `PHY_1000T_CTRL`, `MII_CR_AUTO_NEG_EN`, `MII_CR_RESTART_AUTO_NEG`, and advertisement bits.

## Integration points

- Main driver reset/open/shutdown paths power the PHY up or down and indirectly call link setup through MAC helper operations.
- Watchdog/link state handling in `igc_main.c` depends on `hw->mac.get_link_status`, link polling, and downshift state.
- Hardware invariant code outside this subset is expected to install `igc_read_phy_reg_gpy()` and `igc_write_phy_reg_gpy()` into `hw->phy.ops`.
- Flow-control negotiation integrates with `hw->fc.current_mode`; invalid flow-control mode causes `igc_phy_setup_autoneg()` to return `-IGC_ERR_CONFIG`.

## Risks

- MDIC accesses reject offsets above `MAX_PHY_REG_ADDRESS`; callers using GPY offsets must encode MMD selection correctly or risk `-IGC_ERR_PARAM`.
- XMDIO access goes through `hw->phy.ops.write_reg/read_reg`; if those callbacks point back into GPY helpers incorrectly, recursion or wrong addressing would be possible.
- Autonegotiation clears unsupported half-duplex 1000/2500 advertisements silently except for debug logs.
- Reset completion timeout only logs a debug message and still returns the earlier return value, so callers may not see a hard error if `IGC_PHY_RST_COMP` never appears.
- `igc_check_downshift()` currently always reports no speed downgrade, so higher-level warnings depend on future support being added here.

## Test/build signals

- Build signals include successful resolution of public symbols declared in `igc_phy.h`.
- Link-up testing should exercise `igc_setup_copper_link()`, advertisement programming, `igc_phy_has_link()`, and flow-control post-configuration.
- Suspend/resume and interface close/open test PHY power transitions and reset sequencing.
- Useful debug strings include `"MDI Read did not complete"`, `"MDI Write did not complete"`, `"MDI Error"`, `"Error Setting up Auto-Negotiation"`, `"Valid link established!!!"`, and reset timeout messages.
