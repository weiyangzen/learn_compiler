# Research: sources/linux/drivers/net/wireless/realtek/rtlwifi/rtl8192c/dm_common.c

## Purpose

`dm_common.c` implements shared dynamic-management behavior for RTL8192C/8188C-family devices: digital initial gain, false-alarm tracking, EDCA turbo, thermal TX-power tracking, dynamic TX power, RF/baseband power saving, rate-adaptive-mask initialization, watchdog orchestration, and Bluetooth coexistence.

## Important APIs/Data Structures

Exported functions include `rtl92c_dm_init()`, `rtl92c_dm_watchdog()`, `rtl92c_dm_write_dig()`, `rtl92c_dm_init_edca_turbo()`, `rtl92c_dm_check_txpower_tracking()`, `rtl92c_dm_init_rate_adaptive_mask()`, `rtl92c_dm_rf_saving()`, `rtl92c_dm_dynamic_txpower()`, `rtl92c_dm_bt_coexist()`, and power-index helpers. Important data lives in `rtlpriv->dm`, `dm_digtable`, `dm_pstable`, `falsealm_cnt`, `ra`, `btcoexist`, `stats`, `phy`, and `efuse`. Static OFDM/CCK swing tables drive thermal compensation.

## Control Flow

Initialization sets DM type/flags, DIG defaults, dynamic TX power, EDCA turbo state, rate-adaptive mask policy, TX-power tracking, baseband power saving, and RSSI defaults. The watchdog first checks firmware power-save and RF state, then runs PWDB monitoring, DIG, false-alarm statistics, dynamic BB power saving, dynamic TX power, thermal tracking, BT coexistence, and EDCA turbo. Thermal tracking alternates trigger/read phases, reads RF thermal meter values, optionally runs LC/IQ calibration, adjusts OFDM/CCK swing registers, and updates cached thermal state. BT coexistence polls BT activity registers, RSSI state, Wi-Fi connect transitions, then updates GPIO, EDCA, RF, and TX power policy.

## Dependencies

It includes `dm_common.h`, `phy_common.h`, rtlwifi PCI/base/core headers, and exports symbols. It depends on register constants from RTL8192CE headers, BB/RF accessors, PHY calibration helpers, mac80211 link state, and stats maintained by RX/TX code.

## Integration Points

Chip-specific drivers call `rtl92c_dm_init()` during setup and `rtl92c_dm_watchdog()` periodically. Firmware/HW callbacks provide power-save state. PHY code supplies TX power and calibration routines. BT coexistence state influences EDCA writes and RF register changes. TX power code in chip-specific RF files may consult dynamic high-power levels set here.

## Risks

Several routines use static state (`initialized`, EDCA counters, media-connect tracking), which can be problematic if multiple devices share the module. Register writes are highly hardware-specific and can degrade sensitivity or throughput if thresholds are wrong. Thermal tracking indexes swing tables with signed/unsigned adjustments, so bounds are critical. Watchdog work is skipped in firmware power-save states, which can delay adaptation.

## Test/Build Signals

Build signals include exported-symbol resolution for dependent modules. Runtime signals are stable RSSI/signal behavior, changing false-alarm counters, no DIG instability, throughput improvements from EDCA turbo, sane TX power near strong signals, thermal compensation without calibration failures, and BT coexistence behavior when BT activity changes.
