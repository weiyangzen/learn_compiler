# Research: sources/linux/drivers/net/ethernet/amd/xgbe/xgbe-mdio.c

## Purpose
This file is the generic MDIO/PHY orchestration layer shared by XGBE PHY implementations. It owns clause 37 and clause 73 autonegotiation setup, interrupt handling, state machines, link status processing, mode selection glue, flow-control resolution, PHY start/stop/reset lifecycle, and module EEPROM delegation.

## Important APIs and Data Structures
- `struct xgbe_phy_if` is filled by `xgbe_init_function_ptrs_phy()` with generic PHY operations.
- `pdata->phy_if.phy_impl` holds version-specific PHY callbacks supplied by `xgbe-phy-v1.c` or `xgbe-phy-v2.c`.
- `pdata->an_mode`, `an_state`, `an_result`, `kr_state`, `kx_state`, `an_int`, and `an_workqueue` hold autonegotiation state.
- `xgbe_change_mode()` maps `enum xgbe_mode` values to MAC speed programming and PHY implementation mode changes.
- `xgbe_phy_status()` is the periodic status path that updates carrier state and Tx queues.

## Control Flow
PHY initialization initializes AN work structures and mutexes, reads FEC capability, calls implementation `init()`, copies supported to advertising link modes, initializes software PHY state, fixes up pause advertising, and optionally dumps registers.

Start calls implementation `start()`, requests a separate AN IRQ when needed, sets the initial supported mode, initializes and enables AN, and invokes `xgbe_phy_config_aneg()`. Configuration serializes on `an_mutex`, calls implementation `an_config()`, sets fixed or autoneg mode, disables and clears all AN state, initializes CL37 or CL73 advertisement registers, restarts AN, and sets link-error state on failure.

AN interrupts are split into top-half/bottom-half handlers, with CL37 and CL73 specific interrupt capture. Workqueue state machines consume saved interrupt bits, perform CL73 page/next-page/KR training handling, switch mode on incompatible links, mark results, and re-enable interrupts. Link status polls implementation `link_status()`, handles AN restarts and timeouts, derives final mode/speed, sets carrier, and wakes or stops Tx queues.

## Dependencies
This file depends on Linux MDIO/PHY definitions, workqueues, interrupts, jiffies, bit operations, and XGBE XMDIO/XP register macros. It delegates all hardware-specific mode programming and link interpretation to the PHY implementation callbacks and all MAC speed/flow-control changes to `pdata->hw_if`.

## Integration Points
- `xgbe-main.c` installs this generic layer before selecting PHY v1 or v2 implementation callbacks.
- `xgbe-ethtool.c` calls generic `phy_config_aneg`, `phy_valid_speed`, `module_info`, and `module_eeprom` callbacks.
- Bus probes provide the AN IRQ number and version data that controls interrupt reissue behavior.
- Netdev open/close and service paths call `phy_start`, `phy_stop`, `phy_status`, and `phy_reset`.

## Risks
AN state is concurrent between IRQ, workqueue, link polling, and ethtool reconfiguration, making `an_mutex`, interrupt disable/enable order, and work flushing important. CL73 fallback between KR and KX can loop if advertisement state and implementation mode switching disagree. Link-down handling intentionally stops Tx queues without resetting BQL; changing that path can cause BQL assertions or packet queuing during no-link windows. KR training timeout handling must avoid restarting AN while training is still active.

## Test and Build Signals
Build signals include callback-table completeness and MDIO symbol compatibility. Runtime signals include CL37 BaseX/SGMII and CL73 backplane negotiation, incompatible-link fallback between KR/KX, KR training with FEC negotiation, fixed-link operation, separate and combined AN interrupt modes, link timeout recovery, carrier transitions, and module EEPROM access through PHY implementations.
