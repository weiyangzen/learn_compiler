# Research: sources/linux/drivers/net/wireless/realtek/rtlwifi/rtl8192du/phy.c

## Purpose
This file implements most RTL8192DU PHY bring-up and runtime radio control for the USB dual-MAC chip. It programs MAC/BB/RF tables, switches bandwidth, bands, and channels, performs IQK/LC calibration, maintains per-band calibration reload state, and drives RF power transitions.

## Important APIs/Data Structures
- Public APIs include `rtl92du_phy_query_bb_reg()`, `rtl92du_phy_set_bb_reg()`, `rtl92du_phy_mac_config()`, `rtl92du_phy_bb_config()`, `rtl92du_phy_rf_config()`, `rtl92du_phy_set_bw_mode()`, `rtl92du_phy_sw_chnl()`, `rtl92du_phy_set_rf_power_state()`, `rtl92du_phy_iq_calibrate()`, `rtl92du_phy_lc_calibrate()`, `rtl92du_update_bbrf_configuration()`, and `rtl92du_phy_init_pa_bias()`.
- Static RF/channel parameter arrays map 2.4 GHz and 5 GHz channel ranges to register values, IMR settings, and target-channel calibration indices.
- The file relies heavily on `struct rtl_priv`, `struct rtl_phy`, `struct rtl_hal`, `struct rtl_mac`, `struct rtl_ps_ctl`, `struct bb_reg_def`, and shared rtlwifi register helpers.
- Table-driven configuration consumes arrays declared in `table.h`: PHY register, power-group, MAC, AGC, and radio arrays.

## Control Flow
Initialization enters through `rtl92du_phy_mac_config()`, `rtl92du_phy_bb_config()`, and `rtl92du_phy_rf_config()`. MAC and BB paths walk generated arrays and write registers, while RF setup delegates to `rtl92du_phy_rf6052_config()` and `rtl92du_phy_config_rf_with_headerfile()`.

Channel changes go through `rtl92du_phy_sw_chnl()`, which validates the requested channel, updates RF channel registers, switches band-specific BB/RF settings, reloads IQK/LCK data, and adjusts CCK/OFDM tables. Bandwidth changes enter `rtl92du_phy_set_bw_mode()`, updating MAC bandwidth state, secondary-channel placement, and BB/RF bandwidth fields.

Calibration is split into smaller routines for path A/path B and 2G/5G-normal cases. `rtl92du_phy_iq_calibrate()` runs repeated IQK attempts, compares candidate results, stores per-channel/per-band matrix values, and fills BB correction registers. `rtl92du_phy_lc_calibrate()` temporarily pauses traffic, manipulates RF modes, waits for LCK completion, and restores prior state.

Power control enters `rtl92du_phy_set_rf_power_state()`, which serializes RF on, sleep, and off transitions, updates software power state, and calls helpers such as `_rtl92du_phy_set_rfon()` and `_rtl92du_phy_set_rfsleep()`.

## Dependencies
- Includes rtlwifi core, power-save, USB, efuse, common RTL8192D register/PHY/RF headers, and local `phy.h`, `rf.h`, and `table.h`.
- Depends on register constants from `../rtl8192d/reg.h`, `../rtl8192d/def.h`, and calibration helpers/macros from `phy_common.h` and `rf_common.h`.
- Uses `rtl_read_*`, `rtl_write_*`, `rtl_get_bbreg`, `rtl_set_bbreg`, `rtl_get_rfreg`, and `rtl_set_rfreg` as the hardware access layer.

## Integration Points
- `sw.c` exposes these routines through `rtl_hal_ops` for mac80211/rtlwifi channel, bandwidth, BB register, RF power, and calibration callbacks.
- `rf.c` calls `rtl92du_phy_config_rf_with_headerfile()` during RF6052 setup.
- `table.c` supplies static register/value data used by MAC, BB, AGC, and RF configuration paths.
- Shared calibration buffers such as `curveindex_2g` and `curveindex_5g` are allocated by `sw.c` and populated here.

## Risks
- Register programming order is hardware-sensitive; reordering writes or delays can break bring-up or calibration.
- Dual-MAC/dual-PHY paths alter access masks and cross-MAC PHY state, so interface index and band checks are critical.
- Many calibration decisions depend on magic constants, channel tables, and cached per-band results; off-by-one channel indexing could silently degrade RF performance.
- Power transitions interact with firmware/LPS state and must not race with channel, calibration, or traffic activity.

## Test/Build Signals
- Build signal: this file must compile with the RTL8192DU module and resolve all table, register, and common rtlwifi helper symbols.
- Runtime signals include successful firmware/device initialization, no RF/BB configuration failure logs, successful channel changes on 2.4 GHz and 5 GHz, and stable traffic after IQK/LCK.
- Hardware validation should include dual-MAC mode, 20/40 MHz bandwidth changes, RF sleep/wake, and repeated scans across band boundaries.
