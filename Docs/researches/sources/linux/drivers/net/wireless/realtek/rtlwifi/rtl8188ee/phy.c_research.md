# Research: sources/linux/drivers/net/wireless/realtek/rtlwifi/rtl8188ee/phy.c

## Purpose
`phy.c` implements RTL8188EE PHY/RF control: BB/RF register access, table-driven MAC/BB/RF configuration, EFUSE-derived TX power application, channel and bandwidth switching, scan-time DM pause/resume, IQK and LCK calibration, antenna path switching, IO command handling, and RF power-state transitions.

## Important APIs and Data Structures
- Register access API: `rtl88e_phy_query_bb_reg()`, `rtl88e_phy_set_bb_reg()`, `rtl88e_phy_query_rf_reg()`, and `rtl88e_phy_set_rf_reg()`.
- Configuration API: `rtl88e_phy_mac_config()`, `rtl88e_phy_bb_config()`, `rtl88e_phy_rf_config()`, and `rtl88e_phy_config_rf_with_headerfile()`.
- Runtime PHY API: TX power get/set, scan backup/restore, bandwidth/channel switching, IQK/LCK calibration, RF path switch, IO command dispatch, and RF power-state setting.
- Uses `struct bb_reg_def` entries in `rtlphy->phyreg_def`, `struct swchnlcmd` command arrays, EFUSE TX power arrays, IQK backup/matrix fields, and RF6052 helper functions.

## Control Flow
- `rtl88e_phy_bb_config()` initializes BB/RF register definitions, enables BB/RF clocks, applies PHY register arrays, optional PG power-index data, and AGC tables.
- Table handlers process Realtek arrays from `table.h`, including conditional branches keyed by board/interface/platform and sentinel delay entries.
- `rtl88e_phy_sw_chnl()` creates a three-stage channel command sequence: set TX power, write RF channel/bandwidth register, then post commands.
- `rtl88e_phy_set_bw_mode_callback()` updates MAC BW registers, BB modulation/sideband registers, and RF6052 bandwidth.
- IQK performs up to three calibration trials, compares candidate results, fills IQK matrices, saves/restores ADDA/MAC/BB registers, and supports recovery reload.
- RF power-state setting handles ERFON, ERFOFF, and ERFSLEEP, waiting for TX queues before sleep/off and coordinating with IPS/HALT_NIC paths.

## Dependencies
- Includes rtlwifi `wifi.h`, `pci.h`, `ps.h` and rtl8188ee `reg.h`, `def.h`, `phy.h`, `rf.h`, `dm.h`, `table.h`.
- Calls RF6052 functions from `rf.h`, shared power-save functions `rtl_ps_enable_nic()`/`rtl_ps_disable_nic()`, register accessors, LED callbacks through hardware ops, and mac80211 state.
- Relies on table symbols such as `RTL8188EEMAC_1T_ARRAY`, `RTL8188EEPHY_REG_1TARRAY`, `RTL8188EEAGCTAB_1TARRAY`, `RTL8188EEPHY_REG_ARRAY_PG`, and `RTL8188EE_RADIOA_1TARRAY`.

## Integration Points
- `hw.c` calls MAC/BB/RF config, TX power tracking calibration, RF path switching, IQK/LCK, and RF state operations during init and runtime.
- `dm.c` calls TX power set, IQK, LCK, and RF/BB register helpers during thermal tracking and DIG.
- Scan operations call `rtl88e_phy_scan_operation_backup()` to pause/resume dynamic management around scan.
- Channel/bandwidth changes are invoked by mac80211/rtlwifi control paths through this API.

## Risks
- Table parsing uses sentinel values and manual index movement; malformed tables can skip incorrectly or approach bounds.
- Many calibration and RF state paths busy-wait or delay while holding broader driver context.
- Some 2T/RF path B logic exists even though `_rtl88ee_read_chip_version()` forces RF_1T1R for this hardware; dead or partial paths may be less tested.
- `RT_CANNOT_IO(hw)` is hard-coded false in `phy.h`, so IO-stop protection relies on other checks such as `is_hal_stop()`.
- RF power-off waits for TX queues but proceeds after bounded retries, potentially sleeping/offlining with queued frames.

## Test/Build Signals
- Build should verify table symbol availability, RF6052 helper prototypes, and mac80211 channel-type enum use.
- Runtime logs under `COMP_RF`, `COMP_INIT`, `COMP_SCAN`, `COMP_CHAN`, and `COMP_CMD` are key signals.
- Hardware validation should cover channel 1-14 switching, 20/40 MHz changes, scan backup/restore, TX power from EFUSE, IQK/LCK success/failure, RF on/off/sleep, and antenna path changes.
