# Research: sources/linux/drivers/net/wireless/realtek/rtlwifi/rtl8821ae/dm.c

## Purpose

`dm.c` implements dynamic-management logic for the Realtek RTL8821AE/RTL8812AE wireless driver. It is responsible for periodic link-quality adaptation and RF calibration work that depends on runtime statistics, including dynamic initial gain (DIG), false-alarm accounting, RSSI reporting, rate-adaptive-mask state, EDCA turbo tuning, CCK packet-detection thresholds, carrier-frequency-offset/crystal-cap tracking, transmit-power thermal tracking, IQ/LCK calibration scheduling, and RTL8812AE transmit antenna descriptor selection.

The file supports both `HARDWARE_TYPE_RTL8821AE` and `HARDWARE_TYPE_RTL8812AE`. Many routines are shared, but transmit-power tracking and reserved path counts split into 1-path RTL8821AE and 2-path RTL8812AE flows.

## Important APIs and Data Structures

- Public DM entry points implemented here include `rtl8821ae_dm_init()`, `rtl8821ae_dm_watchdog()`, `rtl8821ae_dm_write_dig()`, `rtl8821ae_dm_write_cck_cca_thres()`, `rtl8821ae_dm_init_edca_turbo()`, `rtl8821ae_dm_init_rate_adaptive_mask()`, `rtl8821ae_dm_initialize_txpower_tracking_thermalmeter()`, `rtl8821ae_dm_clear_txpower_tracking_state()`, `rtl8821ae_dm_txpower_track_adjust()`, `rtl8821ae_dm_check_txpower_tracking_thermalmeter()`, `rtl8821ae_dm_txpower_tracking_callback_thermalmeter()`, `rtl8812ae_dm_txpower_tracking_callback_thermalmeter()`, `rtl8821ae_dm_txpwr_track_set_pwr()`, `rtl8812ae_dm_txpwr_track_set_pwr()`, `rtl8821ae_dm_update_init_rate()`, `rtl8821ae_hw_rate_to_mrate()`, and `rtl8821ae_dm_set_tx_ant_by_tx_info()`.
- Core state lives in shared driver structures accessed through helpers such as `rtl_priv(hw)`, `rtl_dm(rtl_priv(hw))`, `rtl_hal(rtl_priv(hw))`, `rtl_mac(rtl_priv(hw))`, and `rtl_efuse(rtl_priv(hw))`. The important mutable substructures are `struct rtl_dm`, `struct dig_t`, `struct false_alarm_statistics`, `struct rate_adaptive`, `struct rtl_phy`, and `struct rtl_ps_ctl`.
- Static tables provide calibration inputs: `txscaling_tbl` and `rtl8821ae_txscaling_table` map swing indexes to BB scaling values, `edca_setting_dl`/`edca_setting_ul` hold peer-specific EDCA BE parameters, and multiple `delta_swing_table_idx_*` tables encode thermal compensation deltas by chip, RF path, band, channel range, and CCK/non-CCK rate class.
- `rtl8821ae_hw_rate_to_mrate()` translates descriptor rates such as `DESC_RATE1M`, `DESC_RATEMCS*`, and `DESC_RATEVHT*` into mac80211/driver management rates such as `MGN_1M`, `MGN_MCS*`, and `MGN_VHT*`. Thermal tracking uses the translated rate to cap BB swing more aggressively for high modulation rates.
- The file uses register constants from `dm.h`, `reg.h`, and ODM definitions to touch BB/RF/MAC state through `rtl_get_bbreg()`, `rtl_set_bbreg()`, `rtl_get_rfreg()`, `rtl_set_rfreg()`, `rtl_read_*()`, and `rtl_write_*()`.

## Control Flow

Initialization begins in `rtl8821ae_dm_init()`. It clears the PHY LCK-in-progress flag under `iqk_lock`, stores driver-controlled DM mode, discovers CCK report format and enabled RX paths, initializes DIG using the current IGI register value, initializes rate-adaptive thresholds, resets EDCA turbo state, initializes thermal tracking from efuse thermal data and current TX swing, and records initial ATC/crystal-cap state.

The main periodic path is `rtl8821ae_dm_watchdog()`. It first queries firmware power-save state with `get_hw_reg()` and suppresses DM work if the RF is off, firmware LPS is active, P2P power save requires sleep, or an RF change is in progress. Under `rf_ps_lock`, the active path runs the following sequence: refresh one-entry/link context, collect and reset false-alarm counters, report RSSI to firmware or the monitor register, run DIG, adjust CCK CCA threshold, refresh rate masks, refresh basic-rate masks, run EDCA turbo selection, adjust dynamic ATC/crystal cap, trigger or consume thermal-meter power tracking, and schedule IQ calibration after link stabilization. It resets the queried beacon count after the lock.

DIG control is split between `rtl8821ae_dm_false_alarm_counter_statistics()`, `rtl8821ae_dm_check_rssi_monitor()`, and `rtl8821ae_dm_dig()`. False alarm counters are read from OFDM/CCK registers and reset. RSSI monitoring computes min/max peer RSSI for AP/adhoc/mesh modes, sends `H2C_RSSI_21AE_REPORT` through `rtl8821ae_fill_h2c_cmd()` when driver rate masks are enabled, and updates `dm_digtable->rssi_val_min`. DIG then derives min/max IGI bounds from link state, RSSI, single-entry status, beacon count, and false-alarm thresholds, and writes the new IGI to path A and optionally path B.

Thermal tracking runs in a two-step trigger/callback pattern. `rtl8821ae_dm_check_txpower_tracking_thermalmeter()` and the RTL8812-specific static variant first trigger RF thermal measurement, then call the appropriate callback on the next watchdog pass. The callbacks average recent thermal values, compare them against efuse and previous thermal values, trigger LCK/IQK when deltas exceed `IQK_THRESHOLD`, choose chip/band/rate delta-swing tables, update per-path OFDM/CCK indexes, clamp them, and apply power through `*_dm_txpwr_track_set_pwr()` in `MIX_MODE` or `BBSWING`.

Rate and traffic adaptation are independent watchdog subflows. `rtl8821ae_dm_refresh_rate_adaptive_mask()` uses RSSI thresholds and hysteresis to select high/middle/low RA states and calls `update_rate_tbl()` for the associated station. `rtl8821ae_dm_check_edca_turbo()` compares recent TX/RX bytes, non-BE packet counts, peer vendor, and frameburst settings, then writes `DM_REG_EDCA_BE_11N` or restores AC parameters.

Dynamic ATC/CFO tracking uses `rtl8821ae_dm_dynamic_atc_switch()`. When disconnected, it enables ATC and restores efuse crystal cap if needed. When linked, it computes CFO in kHz from per-path tails, ignores unchanged packet counts and a first large outlier, adjusts a dynamic CFO threshold, clamps crystal cap to 0..0x3f, and writes the appropriate `REG_MAC_PHY_CTRL` bitfield for RTL8812AE or RTL8821AE.

## Dependencies

This file includes `../wifi.h`, `../base.h`, `../pci.h`, `../core.h`, `reg.h`, `def.h`, `phy.h`, `dm.h`, `fw.h`, `trx.h`, and `../btcoexist/rtl_btc.h`. It depends on common rtlwifi state containers, mac80211 link/opmode definitions, Realtek register helpers, PHY calibration and TX-power helpers, firmware H2C submission, TX descriptor setters, RCU station lookup, driver locks, and hardware-operation callbacks under `rtlpriv->cfg->ops`.

The code directly invokes PHY helpers such as `phy_get_tx_swing_8812A()`, `rtl8821ae_phy_set_txpower_level_by_path()`, `rtl8821ae_phy_lc_calibrate()`, `rtl8821ae_phy_iq_calibrate()`, `rtl8812ae_phy_iq_calibrate()`, `rtl8821ae_do_iqk()`, and `rtl8812ae_do_iqk()`. It uses `rtl8821ae_fill_h2c_cmd()` from `fw.c` for RSSI reports and relies on descriptors through `set_tx_desc_tx_ant()`.

## Integration Points

- Called by driver initialization to seed DM state before normal operation.
- Called by the driver watchdog/timer path to perform periodic adaptation while RF and firmware state allow it.
- Consumes receive statistics, byte counters, beacon query counts, CFO tails, efuse thermal/crystal data, current channel, current band type, peer vendor, and mac80211 association state.
- Produces hardware side effects through BB/RF/MAC register writes, rate table updates, basic-rate updates, EDCA parameter changes, firmware H2C RSSI reports, PHY calibration calls, and TX-power-level recalculation.
- Integrated with firmware C2H rate reports through `rtl8821ae_dm_update_init_rate()`, which stores the current TX rate and immediately reapplies thermal power tracking.
- Integrated with RTL8812AE antenna diversity only at descriptor-fill time through `rtl8821ae_dm_set_tx_ant_by_tx_info()`, which selects the TX antenna from `rtldm->fat_table.antsel_a[mac_id]` when efuse reports `CG_TRX_HW_ANTDIV`.

## Risks

- The watchdog performs many direct hardware writes under `rf_ps_lock`; any callback or register access that sleeps unexpectedly would be risky in this context.
- Some state is static inside functions (`last_txokcnt`, `last_rxokcnt`, and basic-rate `stage`), which can be problematic if multiple devices share the same module instance.
- `rtl8821ae_dm_txpower_tracking_callback_thermalmeter()` has an apparent cross-chip call in the lower-temperature branch: it calls `rtl8812ae_dm_txpwr_track_set_pwr()` even though it is the RTL8821AE callback. That may be intentional reuse or a chip-path bug worth validating.
- Thermal compensation contains signed values stored in fields that may be unsigned depending on declarations outside this file; the code compares some indexes against `< 0`, so type correctness in shared structures is important.
- `rtl8821ae_dm_set_tx_ant_by_tx_info()` indexes `antsel_a[mac_id]` with no local bounds check.
- `dm.h` declares `rtl8821ae_dm_ant_sel_statistics()` and `rtl8821ae_dm_fast_antenna_training_callback()`, but this file does not implement them. If no other object provides them, linking will fail; if they are stale declarations, callers can be misled.
- Large calibration tables are easy to edit incorrectly and have no local compile-time assertions tying table lengths to `TXPWR_TRACK_TABLE_SIZE` or `TXSCALE_TABLE_SIZE`.

## Test and Build Signals

Compile coverage should catch missing prototypes, type mismatches in signed thermal indexes, and missing external definitions for PHY, firmware, and descriptor helpers. Useful runtime signals are `COMP_DIG`, `COMP_POWER_TRACKING`, `COMP_RATE`, `COMP_TURBO`, and `COMP_BB_POWERSAVING` debug logs. Hardware validation should cover association and disassociation, scan suppression, AP/adhoc station-list RSSI aggregation, heavy false-alarm environments, low RSSI basic-rate fallback, thermal changes across bands/rates, P2P power-save interactions, and both RTL8821AE and RTL8812AE paths.
