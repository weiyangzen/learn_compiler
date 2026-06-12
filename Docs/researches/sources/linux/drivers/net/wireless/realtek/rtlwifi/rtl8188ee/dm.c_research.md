# Research: sources/linux/drivers/net/wireless/realtek/rtlwifi/rtl8188ee/dm.c

## Purpose
`dm.c` implements RTL8188EE dynamic management: periodic receiver gain tuning, false-alarm accounting, CCK packet-detection thresholds, EDCA turbo decisions, dynamic TX power, thermal TX power tracking, rate-mask refresh, and antenna-diversity/fast-antenna-training control. It is initialized from `rtl88e_dm_init()` during hardware bring-up and driven by `rtl88e_dm_watchdog()` while RF and firmware power-save state allow active PHY work.

## Important APIs and Data Structures
- Exported entry points: `rtl88e_dm_init()`, `rtl88e_dm_watchdog()`, `rtl88e_dm_write_dig()`, `rtl88e_dm_init_edca_turbo()`, `rtl88e_dm_check_txpower_tracking()`, `rtl88e_dm_init_rate_adaptive_mask()`, `rtl88e_dm_txpower_track_adjust()`, `rtl88e_dm_set_tx_ant_by_tx_info()`, `rtl88e_dm_ant_sel_statistics()`, and `rtl88e_dm_fast_antenna_training_callback()`.
- Static swing tables `ofdmswing_table`, `cck_tbl_ch1_13`, and `cck_tbl_ch14` map thermal/power-tracking decisions to BB/CCK register values.
- Runtime state lives in shared rtlwifi objects: `struct rtl_dm`, `struct dig_t`, `struct false_alarm_statistics`, `struct fast_ant_training`, `struct rate_adaptive`, and `struct ps_t` reached through `rtl_priv(hw)`.
- Antenna-diversity state uses per-MAC-ID arrays such as `main_ant_sum`, `aux_ant_sum`, `antsel_a/b/c`, `ant_sum`, and `ant_cnt`; TX descriptors are updated through descriptor helpers from `trx.h`.

## Control Flow
- `rtl88e_dm_init()` reads the current initial gain, sets DM mode to driver-controlled, initializes DIG, TX power tracking, EDCA turbo, RA mask state, BB power saving state, and antenna-diversity hardware according to EFUSE antenna-diversity type.
- `rtl88e_dm_watchdog()` checks firmware power-save state, P2P power-save state, RF state, and `rfchange_inprogress`; only then it runs PWDB monitoring, DIG adjustment, false-alarm sampling, dynamic TX power, thermal tracking, RA mask refresh, EDCA turbo, and antenna-diversity.
- DIG computes min RSSI, false-alarm pressure, and gain bounds, writes `ROFDM0_XAAGCCORE1`, and updates CCK CCA threshold.
- Thermal tracking alternates between triggering the RF thermal meter and consuming the result. It averages thermal samples, may invoke LCK/IQK, adjusts OFDM/CCK swing indexes, and calls `rtl88e_phy_set_txpower_level()`.
- Antenna diversity either updates hardware idle/TX antenna from RSSI statistics or runs fast training via `fast_antenna_training_timer`.

## Dependencies
- Includes rtlwifi core headers `wifi.h`, `base.h`, `pci.h`, `core.h` plus rtl8188ee `reg.h`, `def.h`, `phy.h`, `dm.h`, `fw.h`, and `trx.h`.
- Calls BB/RF helpers such as `rtl_get_bbreg()`, `rtl_set_bbreg()`, `rtl_get_rfreg()`, `rtl_set_rfreg()`, `rtl88e_phy_set_txpower_level()`, `rtl88e_phy_lc_calibrate()`, and `rtl88e_phy_iq_calibrate()`.
- Uses mac80211 state (`struct ieee80211_hw`, `struct ieee80211_sta`, `NL80211_IFTYPE_*`) and kernel timers/spinlocks.

## Integration Points
- Hardware init in `hw.c` calls `rtl88e_dm_init()` after MAC/BB/RF setup and initial calibration.
- Watchdog scheduling outside this file calls `rtl88e_dm_watchdog()` as the periodic runtime adjustment hook.
- TX path calls `rtl88e_dm_set_tx_ant_by_tx_info()` to stamp antenna-selection bits into descriptors.
- RX/statistics path calls `rtl88e_dm_ant_sel_statistics()` to feed antenna-diversity decisions.
- Rate updates call back into `hw.c` through `rtlpriv->cfg->ops->update_rate_tbl()`.

## Risks
- Many decisions write magic register constants directly; register bit mistakes can silently degrade link quality.
- `rtl88e_dm_pwdb_monitor()` uses static TX/RX counters shared across invocations, so multiple adapters could interfere if this driver supports more than one device instance.
- Thermal and antenna-diversity code assumes RF path A/1T behavior in several places; 2T branches are partial.
- Antenna statistics index by MAC ID and station list order; malformed or unexpected MAC IDs could corrupt per-entry statistics if not constrained upstream.
- Watchdog work runs under `rf_ps_lock` while touching many registers, so long register delays/calibration paths can affect power-state transitions.

## Test/Build Signals
- Compile coverage should include `CONFIG_RTL8188EE` and warnings for signed/unsigned swing index math.
- Runtime signals are debug classes `COMP_DIG`, `COMP_POWER_TRACKING`, `COMP_RATE`, `COMP_POWER`, and `COMP_INIT`.
- Hardware validation should exercise connect/disconnect, scan pause/resume, antenna-diversity-enabled EFUSE variants, thermal changes, P2P power-save, and AP/adhoc station-list paths.
