# Research: sources/linux/drivers/net/wireless/realtek/rtw89/rtw8852c_rfk.c

## Purpose

This file implements RTL8852C RF calibration and RF channel programming for the RTW89 driver. It owns RCK, DACK, IQK, RX DCK, DPK, TSSI, LCK, RF bandwidth/channel programming, MCC RFK channel bookkeeping, scan notification handling, and channel-context callbacks that enable or bypass calibration features.

## Important APIs/Data Structures

- Exported entry points match `rtw8852c_rfk.h`: `rtw8852c_rck()`, `rtw8852c_dack()`, `rtw8852c_iqk()`, `rtw8852c_rx_dck()`, `rtw8852c_rx_dck_track()`, `rtw8852c_dpk_init()`, `rtw8852c_dpk()`, `rtw8852c_dpk_track()`, `rtw8852c_tssi()`, `rtw8852c_tssi_scan()`, `rtw8852c_tssi_cont_en_phyidx()`, `rtw8852c_wifi_scan_notify()`, `rtw8852c_set_channel_rf()`, `rtw8852c_lck_init()`, `rtw8852c_lck_track()`, and `rtw8852c_rfk_chanctx_cb()`.
- Calibration state lives primarily in shared RTW89 runtime structures: `rtwdev->dack`, `rtwdev->iqk`, `rtwdev->rx_dck`, `rtwdev->dpk`, `rtwdev->tssi`, `rtwdev->rfk_mcc`, `rtwdev->phystat.avg_thermal`, and `rtwdev->is_tssi_mode`.
- Static register lists and tables such as `rtw8852c_backup_bb_regs`, `rtw8852c_backup_rf_regs`, `_rxk_*`, `_txk_*`, `dpk_par_regs`, `_tssi_de_*`, and `_dck_addr*` encode chip-specific RF/BB programming data.
- `struct rxck_def` packages RX clock control values used by RX BB bandwidth programming.
- DPK-specific enums and constants include `RTW8852C_RF_REL_VERSION`, `RTW8852C_DPK_VER`, `RTW8852C_DPK_RF_PATH`, `RTW8852C_DPK_KIP_REG_NUM`, `enum rtw8852c_dpk_id`, `enum dpk_agc_step`, and `enum dpk_pas_result`.
- TSSI group helper macros encode interpolation groups for channel-dependent efuse and trim deltas, including `TSSI_EXTRA_GROUP()`, `IS_TSSI_EXTRA_GROUP()`, and accessors for adjacent group indices.

## Control Flow

- Path selection is centralized in `_kpath()`: non-DBCC calibrates both paths, while DBCC maps PHY0 to path A and PHY1 to path B. Most public calibrations use this mask to avoid touching the wrong path.
- Backup/restore helpers save selected BB and RF registers around destructive calibration sequences. IQK and DPK use these helpers to preserve operational state after temporary MAC/BB/RF changes.
- RCK runs per RF path in `_rck()`: it saves RF register state, forces RX mode, triggers RCK, polls completion, writes back the calibration result, and restores the saved RF register.
- DACK is wrapped by `rtw8852c_dack()`, which notifies BTC, calls `_dac_cal()`, and then sends the matching stop notification. The lower-level DACK path backs up ADC/DAC/bias/MSBK calibration data into `rtwdev->dack`.
- IQK is wrapped by `rtw8852c_iqk()`: it notifies BTC, stops scheduler TX, waits for RX mode, initializes IQK state once, runs `_iqk()` on selected paths, resumes TX, and notifies BTC completion. `_doiqk()` backs up BB/RF registers, gathers channel info, applies MAC/BB settings, presets IQK, starts LOK/TXK/RXK work, restores AFE/BB/RF state, and records failure fields in `rtwdev->iqk`.
- RX DCK uses `_rx_dck()`, which forces each selected path into RX, optionally pauses TSSI tracking, retries `_set_rx_dck()` and recovery checks, stores the thermal reference, and restores RF state. `rtw8852c_rx_dck_track()` retriggers calibration when thermal delta reaches `RTW8852C_RX_DCK_TH`, except during scanning or on 2 GHz.
- DPK initialization sets runtime enable/reload flags. `rtw8852c_dpk()` notifies BTC, stops TX, waits for RX mode, then calls `_dpk()`. `_dpk()` bypasses calibration for unsupported chip/band/FEM combinations or calls `_dpk_cal_select()`, which handles reload decisions, KIP backup, RF backup, DPK information capture, TSSI pause, RXAGC disable, AFE setup, `_dpk_main()`, DPK on/off state, and final restoration.
- DPK tracking in `_dpk_track()` compares thermal and gain-related state against the stored DPK backing parameters and updates DPD scaling/onoff state as needed.
- TSSI setup in `rtw8852c_tssi()` disables existing TSSI tracking, configures system/TX power/DCK/BB gain/thermal tables/slope/alignment per selected path, enables tracking, and writes efuse-derived DE values. `rtw8852c_tssi_scan()` performs a lighter scan-time update when TSSI mode is already active.
- TSSI efuse-to-DE logic maps channels to CCK, MCS, and trim groups for 2/5/6 GHz. Extra groups interpolate between adjacent efuse entries before writing path-specific TSSI DE registers.
- RF channel programming flows through `rtw8852c_set_channel_rf()`, which calls `rtw8852c_ctrl_bw_ch()` to program RF channel, RF bandwidth, and RX BB/TIA bandwidth for the selected PHY/path.
- LCK tracking records thermal in `rtw8852c_lck_init()` and reruns `_lck()` from `rtw8852c_lck_track()` when thermal drift reaches the threshold.
- MCC and channel-context handling updates `rtwdev->rfk_mcc` table indices in `rtw8852c_mcc_get_ch_info()` and disables/re-enables DPK around MCC start/stop in `rtw8852c_rfk_chanctx_cb()`.

## Dependencies

- Includes RTW89 internals: `chan.h`, `coex.h`, `debug.h`, `fw.h`, `phy.h`, `reg.h`, `rtw8852c.h`, `rtw8852c_rfk.h`, `rtw8852c_rfk_table.h`, and `rtw8852c_table.h`.
- Uses RFK table parsers such as `rtw89_rfk_parser()` and `rtw89_rfk_parser_by_cond()` with many 8852C RFK/TSSI table objects.
- Depends on common RF/BB/MAC accessors: `rtw89_read_rf()`, `rtw89_write_rf()`, `rtw89_phy_read32_mask()`, `rtw89_phy_write32_mask()`, `rtw89_phy_write32_idx()`, and related register helpers.
- Coordinates with BTC through `rtw89_btc_phymap()` and `rtw89_btc_ntfy_wl_rfk()`; some channel RFK sequencing in `rtw8852c.c` also calls BTC preserve-time and connection notifications around this file's routines.
- Uses channel/context helpers such as `rtw89_chan_get()`, `rtw89_get_entity_mode()`, and `rtw89_rfk_chan_lookup()`.
- Uses kernel polling and utility macros such as `read_poll_timeout_atomic()`, `BIT`, `GENMASK`, `FIELD_GET`, `ARRAY_SIZE`, `abs`, and EWMA thermal readers.

## Integration Points

- `rtw8852c.c` calls these exports from chip ops for RFK init, per-channel calibration, band-change scan updates, RFK tracking, channel RF programming, and channel-context callbacks.
- TSSI data populated from efuse/phycap parsing in `rtw8852c.c` is consumed here to program TSSI DE and thermal compensation tables.
- TX scheduling and coexistence are integrated around heavy RFK work: IQK and DPK stop scheduler TX, wait for RX mode, and notify BTC start/stop states.
- Firmware integration appears through RF MCC state: `rtw8852c_mcc_get_ch_info()` updates `rtwdev->rfk_mcc`, and the caller in `rtw8852c.c` sends RF MCC notification to firmware after channel RFK.
- DBCC and MCC integration are path-sensitive. PHY index, channel context index, and current entity mode decide which RF path and channel table slot each calibration should affect.
- Scan integration uses `rtw8852c_wifi_scan_notify()` and `rtw8852c_tssi_default_txagc()` to save and restore default TXAGC offsets across scan start/end.

## Risks

- Calibration routines temporarily rewrite many RF, BB, KIP, AFE, RXAGC, scheduler, and TSSI registers. Missing a restore path can leave the device deaf, overpowered, or stuck in a calibration mode.
- Path selection under DBCC is a common hazard. Accidentally calibrating both paths or the wrong path can disrupt the other PHY/channel context.
- Thermal-triggered tracking depends on stored reference thermal values. Bad initialization or stale values can cause excessive recalibration or missed recalibration after drift.
- DPK bypass decisions depend on chip cut, band, and external PA flags. Incorrect FEM metadata can either skip needed calibration or run DPK where it should be bypassed.
- TSSI channel-group mapping is large and discontinuous, especially for 6 GHz and extra interpolation groups. Off-by-one channel grouping errors directly affect transmit power compensation.
- RFK sequences rely on polling short hardware completion windows. Timeout handling mostly logs and continues, so runtime debug logs are essential for diagnosing marginal hardware.
- MCC start/stop disables DPK and then recalibrates after stop. Incorrect channel-context callbacks can leave DPK disabled or re-enable stale DPK coefficients.

## Test/Build Signals

- Build signal: the file should compile with all RFK table symbols from `rtw8852c_rfk_table.h` and exported prototypes in `rtw8852c_rfk.h`.
- RFK init signal: boot/probe debug logs should show LCK initialization, DPK initialization, RCK, DACK, and RX DCK without repeated timeout messages.
- Channel RFK signal: association or channel switch should run RX DCK, IQK, TSSI, and DPK while scheduler TX is stopped/resumed and BTC receives matching start/stop notifications.
- Tracking signal: thermal changes should trigger DPK/LCK/RX DCK tracking only when thresholds are crossed and not during scanning for RX DCK.
- DBCC/MCC signal: dual-channel operation should update per-channel RFK MCC table indices and calibrate only the selected PHY/path.
- Scan signal: scan start/end should preserve and restore TSSI default TXAGC offsets without leaving TSSI tracking disabled.
- Power/RF signal: after calibration, RX RSSI, TX throughput, and per-chain status should remain stable across 2.4, 5, and 6 GHz bands and across 20/40/80/160 MHz widths.
