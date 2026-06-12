# Research: sources/linux/drivers/net/wireless/realtek/rtw89/rtw8851b_rfk.c

## Purpose

`rtw8851b_rfk.c` implements RTL8851B RF calibration and RF channel programming. It contains DACK, RX DCK, IQK, DPK, TSSI, AACK, LCK, RCK, scan-notification calibration, and RF channel/bandwidth helpers for the one-path RTL8851B chip. The public functions in this file are called by `rtw8851b.c` through chip RFK hooks during hardware initialization, channel changes, scans, and periodic tracking.

Most logic is direct hardware programming: write RF/BB registers, invoke RFK parser tables, poll calibration-done bits, back up and restore state, save calibration results in `rtwdev` RFK state structures, and notify Bluetooth coexistence around long RF calibration operations.

## Important APIs and Data Structures

- Public entry points: `rtw8851b_aack()`, `rtw8851b_lck_init()`, `rtw8851b_lck_track()`, `rtw8851b_rck()`, `rtw8851b_dack()`, `rtw8851b_iqk()`, `rtw8851b_rx_dck()`, `rtw8851b_dpk_init()`, `rtw8851b_dpk()`, `rtw8851b_dpk_track()`, `rtw8851b_tssi()`, `rtw8851b_tssi_scan()`, `rtw8851b_wifi_scan_notify()`, and `rtw8851b_set_channel_rf()`.
- Calibration enums include `enum dpk_id`, `enum dpk_agc_step`, `enum rtw8851b_iqk_type`, `enum rf_mode`, `enum adc_ck`, and `enum dac_ck`.
- TSSI register arrays such as `_tssi_de_cck_long`, `_tssi_de_mcs_20m`, `_tssi_de_mcs_40m`, `_tssi_de_mcs_80m`, `_tssi_de_mcs_5m`, and `_tssi_de_mcs_10m` identify digital-envelope registers per RF path.
- RXK/TXK group tables such as `g_idxrxgain`, `a_idxrxgain`, `a_gain_bb`, `g_gain_bb`, and related arrays provide band-specific calibration search values.
- Backup arrays `rtw8851b_backup_bb_regs`, `rtw8851b_backup_rf_regs`, `dpk_kip_reg`, and `dpk_rf_reg` define state preserved across calibration.
- Shared rtw89 state structures used here include `rtwdev->dack`, `rtwdev->iqk`, `rtwdev->dpk`, `rtwdev->tssi`, `rtwdev->lck`, `rtwdev->phystat`, and channel data from `rtw89_chan_get()`.

## Control Flow

The common RFK wrapper pattern is visible in `rtw8851b_iqk()`, `rtw8851b_rx_dck()`, and `rtw8851b_dpk()`: derive a coexistence PHY map, notify BT coexistence that RFK is starting, stop scheduler TX, wait for the RF path to leave TX mode, run the calibration body, resume scheduler TX, and notify coexistence that RFK stopped.

DACK starts through `rtw8851b_dack()` and `_dac_cal()`. The flow runs die RCK, disables manual DACK state, forces RF modes, performs ADDCK, backs up and reloads ADDCK, runs DACK for S0, performs DADCK, dumps saved values, restores RF direct-control state, marks `dack_done`, and increments the DACK count. Polling failures set timeout fields in `rtwdev->dack`.

RX DCK starts through `rtw8851b_rx_dck()`. Internal helpers print channel information, trigger RF DCK operations for AFE/RFC modes, poll done bits, swap RX baseband offsets into LUTs, and restore RF mode state for the active path.

IQK initializes command/state through `_iqk_init()`, records channel info, backs up BB/RF registers, presets MAC/BB and AFE state, runs per-path LOK/TXK/RXK calibration according to 2 GHz or 5 GHz channel context, checks one-shot completion, writes SRAM/LUT state, restores backed-up registers, and records failure bits and calibration metadata.

DPK uses backup/reload helpers for KIP and RF registers, one-shot DPK commands, gain-loss/AGC loops, PAS calibration, synchronization, thermal tracking, and reload logic. `rtw8851b_dpk_init()` programs by-rate DPD defaults, `rtw8851b_dpk()` performs a full channel calibration, and `rtw8851b_dpk_track()` runs tracking decisions later.

TSSI setup disables TSSI, programs system/TX power control/DCK/thermal-meter/DAC-gain/slope/alignment state for RF path A, enables TSSI, and writes efuse offsets to DE registers for the active channel. Scan-specific TSSI setup is lighter and `rtw8851b_wifi_scan_notify()` resets default TXAGC alignment when scans end.

RF channel programming is exposed through `rtw8851b_set_channel_rf()`. It calls `rtw8851b_ctrl_bw_ch()`, which programs the RF channel, RF bandwidth, and RXBB bandwidth for path A. `_set_ch()` writes RF register 0x18 through `_set_s0_arfc18()` and runs `_lck_check()` to recover synthesizer lock if needed.

## Dependencies

The file includes `coex.h`, `debug.h`, `mac.h`, `phy.h`, `reg.h`, `rtw8851b.h`, `rtw8851b_rfk.h`, `rtw8851b_rfk_table.h`, and `rtw8851b_table.h`.

It depends on low-level rtw89 register APIs: `rtw89_read_rf()`, `rtw89_write_rf()`, `rtw89_phy_read32_mask()`, `rtw89_phy_write32_mask()`, `rtw89_phy_write32()`, `rtw89_write32_mask()`, and RFK table execution through `rtw89_rfk_parser()`. It also depends on scheduler controls `rtw89_chip_stop_sch_tx()` and `rtw89_chip_resume_sch_tx()`, channel lookup `rtw89_chan_get()`, coexistence notifications `rtw89_btc_ntfy_wl_rfk()` and `rtw89_btc_phymap()`, thermal EWMA reads, delay helpers, and `read_poll_timeout_atomic()`.

Register names and masks come from `reg.h`; calibration table symbols come from `rtw8851b_rfk_table.h` and `rtw8851b_table.h`; path counts and chip efuse assumptions come from `rtw8851b.h`.

## Integration Points

- `rtw8851b.c` calls this file from `rtw8851b_rfk_init()`, channel RFK, scan hooks, band-change hooks, periodic RFK tracking, and RF channel setup.
- Bluetooth coexistence is notified around IQK, RX DCK, DPK, and TSSI one-shot work so BT time can be protected or coordination can change during calibration.
- TX scheduler integration prevents normal data transmission while calibration owns the RF path.
- Channel context integration uses `enum rtw89_chanctx_idx` and `rtw89_chan_get()` to select band, channel, bandwidth, and primary channel settings.
- Efuse/PHY capability integration flows through `rtwdev->tssi`, gain trim, thermal state, and DPK/IQK state populated elsewhere.
- RF table integration uses generated RFK definition tables for large register sequences rather than open-coding every write.

## Risks

- Calibration sequencing is fragile. Reordering backup, preset, one-shot, poll, restore, or scheduler-resume steps can leave RF/BB state corrupted or traffic permanently stopped.
- Poll timeouts are common failure boundaries. DACK, ADDCK, DADCK, IQK, DPK, LCK, and RF channel writes all depend on hardware done/busy bits that may behave differently by chip cut or temperature.
- RTL8851B is single-path. Some loops still iterate over generic `RF_PATH_MAX` or path bitmaps; path masks must remain consistent with `RF_PATH_NUM_8851B`.
- The file stores calibration state in shared `rtwdev` structures. Partial failure can leave stale DPK/IQK/TSSI data that later tracking or reload code may reuse.
- Direct RF register programming around channel changes can affect synthesizer lock. `_lck_check()` has recovery steps, but changes here need real hardware validation.
- Coexistence notifications and scheduler stops must be balanced on all paths. New early returns inside public RFK wrappers risk leaving coexistence state or TX scheduling stuck.
- TSSI group mapping and efuse-to-DE writes are channel-dependent. Wrong group selection can produce incorrect transmit power.

## Test and Build Signals

- Build coverage should verify public prototypes match `rtw8851b_rfk.h`, register masks resolve, and generated RFK table symbols are available.
- Initialization logs under `RTW89_DBG_RFK` should show AACK, RCK, DACK, RX DCK, LCK thermal capture, and by-rate DPD setup.
- Channel-change tests should exercise 2.4 GHz and 5 GHz channels at 20/40/80 MHz and confirm RF register 0x18, RXBB bandwidth LUTs, LCK lock checks, IQK, TSSI, and DPK all complete.
- Timeout testing should monitor warnings or debug messages for AACK, DRCK, ADDCK, DADCK, DACK S0, IQK one-shot, DPK one-shot, and LCK busy polling.
- Scan tests should verify TSSI scan setup on band changes and TXAGC/default alignment restoration on scan end.
- Tracking tests should verify `rtw8851b_lck_track()` reruns AACK/LCK when thermal delta reaches `RTW8851B_LCK_TH`, and `rtw8851b_dpk_track()` behaves after initial DPK.
- Coexistence tests should confirm BT RFK notifications bracket IQK/RX DCK/DPK and TSSI one-shot paths and that scheduler TX resumes after each calibration.
