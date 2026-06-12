# Research: sources/linux/drivers/net/wireless/realtek/rtlwifi/rtl8192d/dm_common.c

## Purpose
This file implements RTL8192D common dynamic-management routines shared by the 8192D family. It handles thermal TX power tracking, RX gain tracking, false-alarm accounting, DIG initial-gain adjustment, CCK packet-detection thresholds, EDCA turbo switching, and rate-adaptive-mask initialization.

## Important APIs/Data Structures
Exports include `rtl92d_dm_initialize_txpower_tracking`, `rtl92d_dm_check_txpower_tracking_thermal_meter`, `rtl92d_dm_false_alarm_counter_statistics`, `rtl92d_dm_find_minimum_rssi`, `rtl92d_dm_write_dig`, `rtl92d_dm_dig`, `rtl92d_dm_init_edca_turbo`, `rtl92d_dm_check_edca_turbo`, and `rtl92d_dm_init_rate_adaptive_mask`. Static swing tables `ofdmswing_table`, `cckswing_table_ch1ch13`, and `cckswing_table_ch14` are the core lookup data for thermal compensation. The logic updates `struct rtl_dm`, `struct dig_t`, `struct false_alarm_statistics`, `struct rate_adaptive`, `struct rtl_phy`, and EFUSE thermal fields.

## Control Flow
Thermal tracking alternates between triggering the RF thermal meter and consuming its result in `rtl92d_dm_txpower_tracking_callback_thermalmeter`. The callback computes averaged thermal deltas, optionally runs LC/IQ calibration, maps the delta to OFDM/CCK swing indexes, clamps indexes, and writes BB/RF registers for path A and optionally path B. DIG flow reads false-alarm counters, chooses connected/disconnected state, adjusts IGI, handles excessive false alarms with a recovery lower bound, writes AGC core registers, and updates CCK packet detection when on 2.4 GHz. EDCA turbo periodically compares recent RX/TX byte deltas and writes BE EDCA parameters, restoring normal AC parameters when non-BE traffic or frameburst disabling appears.

## Dependencies
The file depends on rtlwifi common headers plus RTL8192D `reg.h`, `def.h`, `phy_common.h`, and `dm_common.h`. It uses common register helpers such as `rtl_get_bbreg`, `rtl_set_bbreg`, `rtl_get_rfreg`, `rtl_set_rfreg`, `rtl_read_byte`, and `rtl_write_dword`. Calibration calls are indirect through `rtlpriv->cfg->ops->phy_lc_calibrate` and `phy_iq_calibrate`.

## Integration Points
PCI-specific `rtl8192de/dm.c` initializes and invokes these routines from its watchdog. PHY helpers use the TX power tracking state when channel or calibration state changes. Hardware code calls EDCA reset through `set_qos`/AC updates. Rate-mask initialization decides whether later rate updates go through firmware H2C RA masks.

## Risks
Thermal compensation is sensitive to index bounds, signed arithmetic, band mode, internal PA flags, and dual-MAC/single-PHY mode. Register writes are direct hardware programming and incorrect sequencing can degrade radio performance. CCK page-A register access needs the helper lock on non-USB interface index 1. EDCA turbo uses static byte counters, so multi-device or reset sequencing assumptions should be checked carefully.

## Test/Build Signals
Build coverage requires `CONFIG_RTL8192DE` or another user of the common RTL8192D objects. Runtime signals are debug logs under `COMP_POWER_TRACKING`, `COMP_DIG`, `COMP_POWER`, and `COMP_RATR`, successful link stability, stable RSSI/DIG behavior, and absence of RF calibration or false-alarm regressions during scan, 2.4 GHz, 5 GHz, and dual-path operation.
