# Research: sources/linux/drivers/net/wireless/realtek/rtw89/rtw8852a_rfk.c

## Purpose

`rtw8852a_rfk.c` implements RTL8852A RF calibration and RF power-tracking routines. It is the detailed register-sequencing backend for the RFK callbacks wired by `rtw8852a.c`.

The file covers RCK, DACK, IQK, RX DCK, DPK, TSSI initialization, TSSI scan handling, DPK/TSSI tracking, scan notifications, and the private backup/restore, polling, table-parser, and per-path helpers needed to run those calibrations safely on two RF paths and in DBCC mode.

## Important APIs and Data Structures

The externally visible APIs match `rtw8852a_rfk.h`:

- `rtw8852a_rck()`
- `rtw8852a_dack()`
- `rtw8852a_iqk()`
- `rtw8852a_rx_dck()`
- `rtw8852a_dpk()`
- `rtw8852a_dpk_track()`
- `rtw8852a_tssi()`
- `rtw8852a_tssi_scan()`
- `rtw8852a_tssi_track()`
- `rtw8852a_wifi_scan_notify()`

`_kpath()` is a core helper that maps active calibration paths from `rtwdev->dbcc_en` and the PHY index. Non-DBCC calibrates `RF_AB`; DBCC maps PHY 0 to path A and PHY 1 to path B.

Backup metadata is defined by `rtw8852a_backup_bb_regs`, `rtw8852a_backup_rf_regs`, `BACKUP_BB_REGS_NR`, and `BACKUP_RF_REGS_NR`. These support IQK and RFK register preservation around intrusive calibration sequences.

DACK state is stored in `rtwdev->dack` (`struct rtw89_dack_info`), including ADC/DAC DC calibration values, bias values, MSBK values, done flags, and counters. Helpers such as `_addck_backup()`, `_dack_backup_s0()`, `_dack_backup_s1()`, and `_dack_reload()` move values between hardware registers and that state.

IQK uses constants `RTW8852A_NCTL_VER`, `RTW8852A_IQK_VER`, `RTW8852A_IQK_SS`, `RTW8852A_IQK_THR_REK`, and `RTW8852A_IQK_CFIR_GROUP_NR`, plus `enum rtw8852a_iqk_type`. Runtime state lives in `rtwdev->iqk`, with fields for initialization, channel records, table indices, failure flags, times, version, and diagnostic dump enables.

RX DCK uses `RXDCK_VER_8852A` and per-path helpers that can calibrate by AFE or RFC path depending on the `is_afe` argument.

DPK uses `RTW8852A_RF_REL_VERSION`, `RTW8852A_DPK_VER`, `RTW8852A_DPK_TH_AVG_NUM`, `RTW8852A_DPK_RF_PATH`, `RTW8852A_DPK_KIP_REG_NUM`, and `enum rtw8852a_dpk_id`. Runtime state lives in `rtwdev->dpk`, especially current index, backup points, path success, channel/band/bandwidth records, thermal-at-calibration, power scale factors, and enable/reload flags.

TSSI code uses `rtwdev->tssi`, efuse-derived TSSI offsets, thermal values, trim groups, default TXAGC offsets, extra offsets, and tracking state. It also consumes table objects from `rtw8852a_rfk_table.h` and tracking data from `rtw8852a_table.h`.

## Control Flow

RCK flow is simple and per-path. `rtw8852a_rck()` loops over both RF paths and calls `_rck()`. `_rck()` saves an RF reserve register, forces RX mode, triggers RCK, polls for completion, writes the captured calibration value back, applies an ADC offset, toggles RF clock enable, restores the saved register, and logs final RF register values.

DACK flow starts at `rtw8852a_dack()`, which notifies BTC of a DACK window, calls `_dac_cal()`, and sends a stop notification. `_dac_cal()` clears the done flag, saves RF modes, initializes AFE, resets RF reserve state, sets both RF paths into calibration modes, notifies one-shot DACK phases around `_addck()` and `_dack()`, backs up and reloads ADDCK/DACK values, dumps the captured state, marks DACK done, restores RF modes/reserve state, and increments the DACK counter.

IQK flow starts at `rtw8852a_iqk()`. It notifies BTC, stops scheduler TX, waits for selected paths to leave TX mode, initializes IQK state once, and chooses DBCC or non-DBCC calibration. Non-DBCC `_iqk()` dispatches `_doiqk()` for path A, path B, or both based on `_kpath()`. `_doiqk()` records IQK version and count, captures channel info, backs up BB/RF registers, applies MAC/BB settings, presets KIP/IQK, starts LOK/TXK/RXK sub-calibrations, restores IQK/AFE/BB state, restores backups, and ends the BTC one-shot notification.

RX DCK flow starts at `rtw8852a_rx_dck()`. It notifies BTC, stops TX scheduling, waits for RX mode, calls `_rx_dck()` over the active path mask, then resumes TX and ends the notification. `_set_rx_dck()` handles one path and chooses AFE-oriented or RFC-oriented register programming based on `is_afe`.

DPK flow starts at `rtw8852a_dpk()`. It notifies BTC, stops TX scheduling, waits for RX mode, enables DPK state, disables reload, and calls `_dpk()`. `_dpk()` logs versions, checks whether DPK should be bypassed, then either forces bypass or runs `_dpk_cal_select()` for the active paths. DPK subroutines perform KIP backup/reload, one-shot commands for loopback RXIQK, sync, idle/MPA, gain loss, and gain calibration, update backup points, enable/disable DPD tables, and restore normal TX mode. `rtw8852a_dpk_track()` later calls `_dpk_track()`, which recalculates power scale factors from current thermal, stored DPK thermal, TXAGC state, TSSI mode, and TSSI extra offsets.

TSSI initialization starts at `rtw8852a_tssi()`. It obtains the current channel from the channel context, disables TSSI, then for each path applies RF TX power routing, system tables, TX power control BB tables, HE TB control tables, TSSI DCK tables, thermal-meter table programming, DAC gain tables, slope-calibration origin tables, RF gap tables, slope tables, and per-subband PAK tables. It then enables TSSI, writes efuse offsets to DE registers, applies high-power handling, and prepares TX.

TSSI scan flow is split. `rtw8852a_tssi_scan()` reruns a smaller TSSI refresh if both paths are already in TSSI mode: disable, update RF/system/thermal/PAK per path, enable, and rewrite efuse offsets. `rtw8852a_wifi_scan_notify()` runs at scan start/end; scan start saves default TXAGC and changes TSSI averaging, while scan end restores default TXAGC offsets and normal averaging.

## Dependencies

The file includes `coex.h`, `debug.h`, `mac.h`, `phy.h`, `reg.h`, `rtw8852a.h`, `rtw8852a_rfk.h`, `rtw8852a_rfk_table.h`, and `rtw8852a_table.h`.

It depends on RF and PHY register helpers (`rtw89_read_rf`, `rtw89_write_rf`, `rtw89_phy_read32_mask`, `rtw89_phy_write32_mask`, `rtw89_phy_write32_set`, `rtw89_phy_write32_clr`), RFK table parsers (`rtw89_rfk_parser`, `rtw89_rfk_parser_by_cond`), polling helpers (`read_poll_timeout_atomic`), and delay helpers (`udelay`, `fsleep` in adjacent call flows).

It depends on common scheduler control (`rtw89_chip_stop_sch_tx`, `rtw89_chip_resume_sch_tx`), channel lookup (`rtw89_chan_get`), PMAC helpers from `rtw8852a.c`, and BTC notification helpers (`rtw89_btc_ntfy_wl_rfk`, `rtw89_btc_phymap`, `rtw89_btc_path_phymap`).

The TSSI path depends on efuse/phycap data already parsed into `rtwdev->tssi` and on tracking tables such as `rtw89_8852a_trk_cfg` from the RTL8852A table implementation.

## Integration Points

The direct integration point is `rtw8852a.c`, which calls these APIs from RFK chip ops. Initial setup calls RCK/DACK/RX DCK; channel setup calls RX DCK, IQK, TSSI, and DPK; band-change and scan hooks call TSSI scan/scan notify; tracking calls DPK and TSSI tracking.

Bluetooth coexistence integration is extensive. Calibration windows are announced with coarse start/stop and one-shot start/stop notifications so BT coexistence can preserve time, avoid conflicts, and understand WL RFK activity.

MAC scheduling integration is explicit around IQK, RX DCK, and DPK. The routines stop all scheduler TX before intrusive RF/BB operations, wait for selected paths to reach RX mode, and resume TX afterward with the saved enable mask.

PMAC integration appears in DPK/TSSI-related flows that use RTL8852A BB helper APIs to configure test transmit and return TX mode to normal.

Generated RFK table integration is central. Many TSSI and setup operations are expressed as named parser table invocations, while this C file provides the conditional logic, per-path loops, calibration state management, and dynamic table values.

## Risks

Calibration sequences are order-sensitive. Reordering backup, mode forcing, table parsing, one-shot commands, restore steps, or scheduler stop/resume can leave RF/BB registers in calibration state or produce invalid calibration results.

Polling failures are mostly logged and not propagated to the public void APIs. A timeout in RCK, DPK one-shot, RX mode wait, or other calibration polls may allow later steps to run on bad assumptions.

DBCC path selection is a recurring risk. `_kpath()` prevents PHY 0/1 from calibrating the wrong RF path in DBCC mode; any helper that ignores its result can disrupt the other PHY.

Shared state in `rtwdev->dack`, `rtwdev->iqk`, `rtwdev->dpk`, and `rtwdev->tssi` is updated across init, channel changes, scans, and periodic tracking. Callers must serialize RFK flows according to the wider driver locking model to avoid stale or conflicting calibration state.

TSSI programming depends on valid efuse thermal/offset/trim data and channel subband classification. Incorrect efuse parsing or channel metadata can generate wrong thermal tables, RF gap tables, or DE offsets.

DPK tracking combines thermal delta, TXAGC values, TSSI mode, and stored calibration backup points. If any source is zero, stale, or from a different channel index, the new power scale factor can be wrong.

Scan notification is stateful. Missing the scan-end call can leave default TXAGC offsets or averaging settings in their scan-start configuration.

## Test/Build Signals

Build signals include successful compilation with all RFK table symbols resolved and no prototype mismatches with `rtw8852a_rfk.h` or `rtw8852a.h`.

Runtime RFK init signals include debug logs for RCK on both paths, DACK start/finish with DACK dump values, RX DCK execution, and BTC RFK notifications.

Channel-change signals include scheduler TX stop/resume balance, RX-mode wait completion, IQK version/count logs, DPK version/path results, TSSI enablement, and no persistent calibration bypass unless expected.

Tracking signals include periodic DPK track logs with thermal deltas and updated power scale factors, plus TSSI tracking table application and stable TX power behavior over temperature.

Scan signals include balanced `rtw8852a_wifi_scan_notify()` start/end behavior, restoration of default TXAGC offsets, and normal TSSI averaging after scan completion.

Hardware validation is important. The meaningful tests are RFK-heavy bring-up, association and traffic across 2.4 GHz and 5 GHz channels, channel switching, DBCC if available, BT coexistence activity during RFK, thermal drift, and scan while connected.
