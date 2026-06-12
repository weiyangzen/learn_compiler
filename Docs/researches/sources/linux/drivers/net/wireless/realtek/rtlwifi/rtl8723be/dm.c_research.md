# Research: sources/linux/drivers/net/wireless/realtek/rtlwifi/rtl8723be/dm.c

## Purpose
`dm.c` implements RTL8723BE dynamic management: initial gain control, RSSI monitoring, false-alarm accounting, EDCA turbo tuning, EDCCA/CCK threshold control, rate-adaptive mask refresh, crystal/CFO tracking, and thermal TX power tracking.

## Important APIs/data structures
- Exported entry points are `rtl8723be_dm_init`, `rtl8723be_dm_watchdog`, `rtl8723be_dm_write_dig`, `rtl8723be_dm_check_txpower_tracking`, `rtl8723be_dm_init_rate_adaptive_mask`, and `rtl8723be_dm_txpower_track_adjust`.
- Static tables `ofdmswing_table`, `cckswing_table_ch1ch13`, and `cckswing_table_ch14` encode baseband swing values for thermal power compensation.
- EDCA tuning tables `edca_setting_dl` and `edca_setting_ul` select BE parameters by detected peer vendor.
- Driver state flows through `rtlpriv->dm`, `rtlpriv->dm_digtable`, `rtlpriv->falsealm_cnt`, `rtlpriv->ra`, `rtlpriv->mac80211`, `rtlpriv->stats`, and `rtlpriv->btcoexist`.

## Control flow
Initialization sets driver-controlled RA mask mode, EDCA/BB power-saving defaults, TX power tracking state, and ATC/CFO tracking baselines. The periodic `rtl8723be_dm_watchdog` first checks firmware power-save and RF state; if the device is awake and RF is on, it updates one-entry status, samples false alarms, reports RSSI, runs DIG, adjusts EDCCA and CCK CCA thresholds, refreshes rate masks, tunes EDCA, updates ATC/CFO tracking, and advances thermal power tracking.

Thermal tracking alternates between triggering the RF thermal meter and consuming the next sample. On sample consumption it averages recent values, compares deltas against EEPROM thermal data, applies BB swing or TXAGC changes, and schedules LCK/IQK when thresholds are crossed.

## Dependencies
The file depends on rtlwifi core headers, PCI/base/core helpers, `reg.h`, `def.h`, `phy.h`, `dm.h`, RTL8723 common dynamic-management helpers, `fw.h`, `trx.h`, and BT coexistence operations. It uses BB/RF register helpers (`rtl_get_bbreg`, `rtl_set_bbreg`, `rtl_get_rfreg`, `rtl_set_rfreg`), H2C command delivery, mac80211 link/opmode state, and list/spinlock primitives.

## Integration points
`hw.c` calls `rtl8723be_dm_init` at the end of hardware initialization and `rtl8723be_dm_check_txpower_tracking` during bring-up. `phy.c` is called for TX power updates, IQK, and LCK. `fw.c` receives RSSI and power/rate H2C commands through `rtl8723be_fill_h2c_cmd`. mac80211 station state and rtlwifi statistics drive RSSI, peer-vendor, and throughput decisions.

## Risks
The watchdog is register-heavy and gated by power-state locks; running it while firmware is asleep or RF is changing would risk invalid MMIO/RF writes, which the file tries to avoid. Thermal tables and signed index math are hardware-sensitive. `rtl8723be_dm_dynamic_edcca` reads path-B initial gain even though this chip is commonly 1T1R, so assumptions about RF type matter. EDCA turbo uses static previous byte counters and can mis-tune if counters reset unexpectedly.

## Test/build signals
Build signals include successful compilation with common rtl8723 dynamic-management helpers and BT coexistence symbols. Runtime signals include stable association under varying RSSI, sane false-alarm counters, rate mask H2C traffic after RSSI transitions, no watchdog activity during firmware LPS, TX power changes after thermal drift, and no regressions in throughput when EDCA turbo is enabled.
