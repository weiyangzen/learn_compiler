# Research: sources/linux/drivers/net/wireless/realtek/rtlwifi/rtl8723ae/phy.c

## Purpose
`phy.c` implements RTL8723AE physical-layer control: BB/RF register access, MAC/BB/RF table loading, TX power index management, scan backup, bandwidth and channel switching, IQK/LC calibration, antenna path switching, IO commands for dynamic management, and RF power-state transitions.

## Important APIs and Data Structures
- RF register access: `rtl8723e_phy_query_rf_reg()` and `rtl8723e_phy_set_rf_reg()`.
- Configuration: `rtl8723e_phy_mac_config()`, `rtl8723e_phy_bb_config()`, `rtl8723e_phy_rf_config()`, and `rtl8723e_phy_config_rf_with_headerfile()`.
- TX power: `rtl8723e_phy_get_txpower_level()`, `rtl8723e_phy_set_txpower_level()`, and `rtl8723e_phy_update_txpower_dbm()`.
- Channel/bandwidth: `rtl8723e_phy_set_bw_mode()`, `rtl8723e_phy_set_bw_mode_callback()`, `rtl8723e_phy_sw_chnl()`, and `rtl8723e_phy_sw_chnl_callback()`.
- Calibration and power: `rtl8723e_phy_iq_calibrate()`, `rtl8723e_phy_lc_calibrate()`, `rtl8723e_phy_set_rfpath_switch()`, `rtl8723e_phy_set_io_cmd()`, and `rtl8723e_phy_set_rf_power_state()`.
- Key state lives in `struct rtl_phy`, `struct rtl_efuse`, `struct rtl_ps_ctl`, `struct rtl_mac`, and dynamic-management structures.

## Control Flow
RF reads/writes take `rtlpriv->locks.rf_lock`, use direct serial RF access unless `rtlphy->rf_mode == RF_OP_BY_FW`, apply bitmask extraction or replacement, and warn that firmware serial write is deprecated when that path is selected.

BB/MAC/RF configuration is table-driven. `rtl8723e_phy_mac_config()` writes `RTL8723EMAC_ARRAY`; `rtl8723e_phy_bb_config()` enables BB clocks/resets, initializes BB/RF register definitions, and calls `_rtl8723e_phy_bb8192c_config_parafile()`. That helper writes baseband and AGC arrays and captures power-group offsets from `RTL8723EPHY_REG_ARRAY_PG`. `rtl8723e_phy_rf_config()` delegates to RF6052 setup in `rf.c`.

TX power updates load per-channel CCK/OFDM indices from EFUSE-derived arrays, remember current indexes, then call RF6052 CCK and OFDM programming helpers. `rtl8723e_phy_update_txpower_dbm()` converts dBm to indexes and rewrites all channel/path power tables before applying the current channel.

Bandwidth switching checks in-progress and HAL-stop state, writes MAC bandwidth/RRSR sideband fields, updates BB CCK/OFDM sideband and RF bandwidth, then clears `set_bwmode_inprogress`. Channel switching builds pre/RF/post command arrays, sets TX power, writes `RF_CHNLBW` channel bits for all RF paths, applies a UMC-B channel-6 special case, and advances stage/step state.

IQ calibration runs up to three attempts through `_rtl8723e_phy_iq_calibrate()`, compares results with `_rtl8723e_phy_simularity_compare()`, fills the path-A IQ matrix when a candidate is valid, and saves/restores ADDA/MAC/BB registers through shared RTL8723 helpers. LC calibration pauses TX or masks BB activity, toggles RF calibration, waits 100 ms, and restores state.

RF power-state changes handle ERFON by enabling NIC or RF registers and setting LEDs, ERFOFF by optionally disabling the NIC or powering off LEDs, and ERFSLEEP by waiting for non-beacon TX queues to drain before entering RF sleep.

## Dependencies
- Uses register constants from `reg.h`, chip definitions from `def.h`, RF6052 helpers from `rf.h`, DM helpers from `dm.h`, table arrays from `table.h`, and common RTL8723 PHY helpers from `../rtl8723com/phy_common.h`.
- Calls rtlwifi PCI/power helpers from `../pci.h` and `../ps.h`.
- Heavily uses `rtl_set_bbreg()`, `rtl_get_bbreg()`, `rtl_set_rfreg()`, and `rtl_get_rfreg()` abstractions.

## Integration Points
- `hw.c` calls MAC/BB/RF config during hardware init and invokes calibration after RF setup.
- `sw.c` exposes bandwidth, channel, scan backup, RF power, BB/RF register access, and related callbacks through `rtl_hal_ops`.
- `rf.c` depends on PHY state and calls `rtl8723e_phy_config_rf_with_headerfile()` for table loading.
- `trx.c` receives signal/rate behavior affected by PHY configuration and TX power.

## Risks
- Register-table interpretation depends on sentinel delay values (`0xfe` through `0xf9`); changing loops can accidentally write sentinels as registers.
- Channel switching assumes 2.4 GHz channels 1-14 and warns outside that range.
- Power-state changes wait on TX queues with bounded polling; busy queues can still force RF sleep after warnings.
- Calibration writes many BB/RF registers and relies on backup arrays; incomplete restore can degrade RF performance.
- `RT_CANNOT_IO(hw)` is defined as `false` in the header, so software guards cannot block IO in this file.

## Test and Build Signals
- Build requires local table lengths and common RTL8723 PHY helper prototypes to match.
- Runtime signals include successful BB/RF config, stable channel switches, correct 20/40 MHz operation, valid TX power on all channels, working scan pause/resume, and no RF power-state hangs.
- RF quality testing should cover association throughput, RSSI stability, calibration after reload/resume, and IPS/LPS transitions.
