# Research: sources/linux/drivers/net/wireless/realtek/rtw89/rtw8852bt_rfk.c

## Purpose

`rtw8852bt_rfk.c` implements RTL8852BT RF calibration and RF channel programming. It covers RCK, DACK, RX DCK, IQK, DPK initialization/calibration/tracking, TSSI setup/scan/alignment, channel and bandwidth RF register programming, MCC channel RFK bookkeeping, and channel-context callbacks.

## Important APIs and Data Structures

- Version/path constants: `RTW8852BT_RXDCK_VER`, `RTW8852BT_IQK_VER`, `RTW8852BT_DPK_VER`, `RTW8852BT_SS`, `RTW8852BT_TSSI_PATH_NR`, and `DPK_RF_PATH_MAX_8852BT`.
- Local enums: `rf_mode`, `rtw8852bt_dpk_id`, `dpk_agc_step`, `rtw8852bt_iqk_type`, `adc_ck`, and `dac_ck`.
- TSSI register arrays: `_tssi_trigger`, `_tssi_cw_rpt_addr`, `_tssi_cw_default_addr`, `_tssi_cw_default_mask`, and per-path DE register arrays.
- Backup register arrays: `rtw8852bt_backup_bb_regs`, `rtw8852bt_backup_rf_regs`, and `rtw8852bt_backup_kip_regs`.
- Public RFK entry points declared in `rtw8852bt_rfk.h`: `rtw8852bt_rck`, `rtw8852bt_dack`, `rtw8852bt_iqk`, `rtw8852bt_rx_dck`, `rtw8852bt_dpk_init`, `rtw8852bt_dpk`, `rtw8852bt_dpk_track`, `rtw8852bt_tssi`, `rtw8852bt_tssi_scan`, `rtw8852bt_wifi_scan_notify`, `rtw8852bt_set_channel_rf`, `rtw8852bt_mcc_get_ch_info`, and `rtw8852bt_rfk_chanctx_cb`.
- RFK table objects from `rtw8852bt_rfk_table.h` feed TSSI system, TX power, DCK, DAC gain, slope, and alignment programming through `rtw89_rfk_parser`.

## Control Flow

Low-level helpers back up BB/RF/KIP registers, force TX/RX clock modes, adjust BB/AFE settings, poll calibration completion, reload saved state, and program RF registers. RCK loops over both RF paths. DACK runs DAC calibration under BTC RFK start/stop notifications. RX DCK and IQK stop scheduler TX, wait for RX mode, run calibration, resume scheduler TX, and notify BTC.

IQK is decomposed into path setup, one-shot operations, LOK, TX, RX, restore, MAC/BB preset, and per-path channel-info capture. DPK is decomposed into bypass decisions, KIP preset/restore, loopback RXIQK, RF settings, AGC, PAS reads, sync checks, gain-loss handling, result fill, reload checks, and periodic thermal/gain tracking.

TSSI setup disables DPK/TSSI, applies RF and table-backed system programming, initializes TX power controls, DCK, thermal-meter tables, DAC gain, slope, default alignment, optional hardware-TX alignment, then enables TSSI and applies efuse-derived DE values. Scan handling reuses saved alignment when available or falls back to default alignment, and scan-end notification restores default TXAGC offsets.

RF channel programming sets channel and bandwidth in both DAV and non-DAV RF register views for paths A and B, handles LCK checking on path A, and sets RXBB bandwidth. MCC support stores channel/band descriptors in `rtwdev->rfk_mcc`. Channel-context callbacks disable DPK during MCC start and re-enable plus recalibrate on MCC stop.

## Dependencies

Direct includes are `chan.h`, `coex.h`, `debug.h`, `fw.h`, `mac.h`, `phy.h`, `reg.h`, `rtw8852bt.h`, `rtw8852bt_rfk.h`, `rtw8852bt_rfk_table.h`, and `rtw8852b_common.h`. Within this work item, it depends on the path constants from `rtw8852bt.h`, public prototypes from `rtw8852bt_rfk.h`, and RFK table declarations from `rtw8852bt_rfk_table.h`.

## Integration Points

- `rtw8852bt.c` calls these functions from chip ops for RFK init, per-channel RFK, band changes, scan notifications, DPK tracking, channel RF programming, and channel-context callbacks.
- BTC integration occurs around DACK, IQK, RX DCK, TSSI, and per-channel RFK through RFK notifications and PHY maps.
- Firmware integration appears in MCC RF notification after channel RFK and in included firmware interfaces.
- TSSI table integration uses the table objects defined in `rtw8852bt_rfk_table.c`.
- `rtwdev` state integration covers `dpk`, `iqk`, `tssi`, `rfk_mcc`, efuse fields, current channel context, DBCC path mapping, and debug logging.

## Risks

- Many routines directly program RF/BB registers with tight polling and delay assumptions; wrong masks or timing can leave RF paths stuck or miscalibrated.
- Calibration paths pause TX scheduler state and must always resume it; error handling that skips resume would affect traffic.
- DPK state is cached by path/index and can be bypassed, reloaded, or disabled during MCC. Incorrect `cur_idx`, thermal, channel, or band bookkeeping can reuse stale calibration.
- TSSI alignment caches are band/path indexed. A bad channel-to-band mapping can apply an inappropriate alignment table or efuse DE group.
- RF channel programming writes both DAV and non-DAV register views. Divergence between those views can make later calibration observe a different channel/bandwidth than data path hardware.
- Several helper functions are non-static despite underscored names, so accidental external linkage collisions or unintended use are possible.
- The file assumes two RF paths in many loops and arrays; path-count changes require broad review.

## Test and Build Signals

- Build should validate all register masks, RFK table symbols, public prototypes, and enum/type usage.
- RFK debug output should show versioned DPK/IQK/RXDCK execution, successful one-shot polling, and absence of invalid RF data or LCK timeout logs.
- Association and channel-switch testing should show RX DCK, IQK, TSSI, and DPK running in order with TX resumed afterward.
- Scan testing should exercise `rtw8852bt_wifi_scan_notify()` and TSSI scan paths, including default TXAGC restoration at scan end.
- MCC testing should disable DPK at MCC start, re-enable it at stop, and update RFK channel table indices.
- TX power and EVM/RSSI stability across 2.4 GHz and 5 GHz channels are practical signals that TSSI, DPK, and channel RF programming agree.
