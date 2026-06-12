# Research: sources/linux/drivers/net/wireless/realtek/rtw89/rtw8852b_rfk.c

## Purpose

`rtw8852b_rfk.c` implements RTL8852B RF calibration and RF channel programming. It contains RCK, DACK, RX DCK, IQK, DPK, TSSI alignment/tracking, scan notification handling, RF bandwidth/channel writes, MCC RFK channel bookkeeping, and channel-context RFK callbacks.

## Important APIs and Data Structures

Version and dimension constants include `RTW8852B_RXDCK_VER`, `RTW8852B_IQK_VER`, `RTW8852B_IQK_SS`, `RTW8852B_RXK_GROUP_NR`, `RTW8852B_TSSI_PATH_NR`, `RTW8852B_RF_REL_VERSION`, `RTW8852B_DPK_VER`, `RTW8852B_DPK_RF_PATH`, and DPK TXAGC limits.

Enums classify DPK IDs, DPK AGC steps, and IQK types. Static arrays define TSSI trigger/report/default registers, TSSI DE register addresses, RXK gain/attenuation groups, DPK/RFK backup register lists, and non-DBCC path programming tables.

The public API surface matches `rtw8852b_rfk.h`: `rtw8852b_dpk_init()`, `rtw8852b_rck()`, `rtw8852b_dack()`, `rtw8852b_iqk()`, `rtw8852b_rx_dck()`, `rtw8852b_dpk()`, `rtw8852b_dpk_track()`, `rtw8852b_tssi()`, `rtw8852b_tssi_scan()`, `rtw8852b_wifi_scan_notify()`, `rtw8852b_set_channel_rf()`, `rtw8852b_mcc_get_ch_info()`, and `rtw8852b_rfk_chanctx_cb()`.

Internal helpers manage BB/RF backup/restore, direct RF control, IQK one-shot and path selection, RX DCK setup, RCK, DACK substeps, DPK KIP state, DPK AGC/sync/gain/loss/result handling, TSSI thermal/DE/alignment tables, hardware TX for TSSI calibration, and RF channel/bandwidth programming.

## Control Flow

RCK iterates both RF paths and runs `_rck()`. DACK notifies BTC of DACK start/stop and runs `_dac_cal()`, which performs AFE/DRCK/ADDCK/DACK substeps and backup/reload.

IQK flow notifies BTC, stops scheduler TX, waits for RX mode, initializes IQK state once, chooses the calibration path from DBCC/PHY state, backs up BB/RF registers, applies MAC/BB and IQK presets, runs LOK/TXK/RXK by path, restores hardware state, resumes TX, and stops BTC RFK notification.

RX DCK flow similarly notifies BTC, stops TX, waits for RX mode, runs `_rx_dck()` for the selected PHY/path, resumes TX, and notifies stop.

DPK flow notifies BTC, stops TX, waits for RX mode, marks DPK enabled/reload disabled, bypasses or calibrates depending on channel state, runs KIP preset/power/AGC/sync/gain/loss/result subflows, resumes TX, and later tracks thermal/power changes in `rtw8852b_dpk_track()`.

TSSI flow disables TSSI, configures RF/system/TX power/DCK/tmeter/DAC/slope/alignment per RF path, pauses TX for optional hardware TX alignment, enables tracking, and writes efuse-derived DE values. Scan flow caches or restores per-channel alignment/default TXAGC behavior through `rtw8852b_wifi_scan_notify()`.

RF channel programming writes RF register 0x18-style channel and bandwidth fields for both paths and both address forms, checks/retries LCK on path A, and updates RXBB bandwidth. `rtw8852b_set_channel_rf()` wraps this using `struct rtw89_chan`.

MCC flow stores channel/band descriptors in `rtwdev->rfk_mcc`, selects a table index via RFK channel lookup, disables DPK on MCC start, and reruns DPK on MCC stop.

## Dependencies

The file includes `chan.h`, `coex.h`, `debug.h`, `mac.h`, `phy.h`, `reg.h`, `rtw8852b.h`, `rtw8852b_common.h`, `rtw8852b_rfk.h`, `rtw8852b_rfk_table.h`, and `rtw8852b_table.h`. It depends on RFK table parser definitions, common 8852Bx BB/TSSI helpers, BTC notification helpers, channel lookup helpers, MAC scheduler stop/resume, RF/PHY register accessors, and tracking data structures embedded in `rtw89_dev`.

Kernel dependencies include polling helpers, delay helpers, bitfield helpers, and time accounting for TSSI alignment duration.

## Integration Points

`rtw8852b.c` calls this file through chip RFK ops: initial RFK, per-channel RFK, band-change TSSI scan, scan notifications, periodic tracking, and channel-context listener callbacks.

`rtw8852b_common.c` integration appears through TSSI backup/restore and BB TX mode/path helpers. BTC integration appears through `rtw89_btc_ntfy_wl_rfk()`, `rtw89_btc_phymap()`, connection RFK notifications, and BT-preserve windows in the caller.

The RFK table headers provide declarative register sequences consumed by `rtw89_rfk_parser()` and conditional parser helpers. Channel management integrates through `rtw89_chan_get()`, `rtw89_mgnt_chan_get()`, `struct rtw89_chan`, and MCC channel descriptors.

## Risks

RF calibration is highly stateful. Missing backup/restore, wrong path mask, wrong DBCC/MCC channel context, or incorrect scheduler pause can leave RF/BB registers in calibration state or calibrate the wrong channel.

Polling timeouts in IQK, DACK, DPK, TSSI, and LCK paths are hardware-sensitive. Timeout handling is mostly debug/reporting oriented, so failures can degrade RF performance without always aborting higher-level flows.

DPK and TSSI share transmit-power and thermal state. Incorrect interaction with `rtwdev->is_tssi_mode`, DPK backup slots, or thermal EWMA values can produce wrong power tracking.

RF channel writes touch both direct and shadow register address forms and use path-A LCK checks. Any mismatch between bandwidth/channel fields and actual `struct rtw89_chan` state can cause off-channel operation or RXBB bandwidth errors.

MCC handling disables and reruns DPK around channel-context transitions. Incorrect table index selection or failure to restore DPK after MCC stop can degrade multi-channel operation.

## Test and Build Signals

Build signals include successful compilation against RFK table symbols, register masks, BTC APIs, channel helpers, and common 8852Bx helpers. Prototype agreement with `rtw8852b_rfk.h` is required.

Runtime signals should include RFK debug logs for RCK, DACK, RX DCK, IQK, DPK, DPK tracking, TSSI setup/alignment, scan start/end, RF channel/bandwidth writes, LCK checks, and MCC start/stop. Hardware validation should measure association stability, RSSI/RSSI conversion consistency, EVM/throughput before and after channel switches, thermal TX power tracking, scan behavior, and Bluetooth coexistence during RFK.
