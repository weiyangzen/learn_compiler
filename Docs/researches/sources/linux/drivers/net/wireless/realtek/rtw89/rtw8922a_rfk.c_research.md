# Research: sources/linux/drivers/net/wireless/realtek/rtw89/rtw8922a_rfk.c

## Purpose
This file implements RTL8922A RF calibration support that is separated from the main chip file. It controls TSSI tracking, RF band/channel/bandwidth programming, synthesizer power state for DBCC/MLO modes, RFK channel table reload selection, and RFK hardware initialization.

## Important APIs/Data Structures
- `rtw8922a_tssi_cont_en_phyidx()`: public TSSI continuous-tracking gate that selects RF path A, path B, or both depending on `mlo_dbcc_mode`.
- `rtw8922a_set_channel_rf()`: public RF channel-switch entry, implemented through `rtw8922a_ctl_band_ch_bw()`.
- `_rf_syn_pow`: local synthesizer state enum with all-on, all-off, A-on/B-off, and A-off/B-on modes.
- `rtw8922a_chlk_reload_sel_tbl_v0()` and `_v1()`: RFK MCC table lookup/update paths, selected by firmware feature `RFK_PRE_NOTIFY_MCC_V1`.
- `rtw8922a_rfk_hw_init()`, `rtw8922a_pre_set_channel_rf()`, and `rtw8922a_post_set_channel_rf()`: public lifecycle hooks used by `rtw8922a.c`.

## Control Flow
Channel RF setup starts in `rtw8922a_set_channel_rf()`, which calls `rtw8922a_ctl_band_ch_bw()`. That routine reads current RF channel registers for both paths, determines the active calibration path mask and synthesizer path, validates RF reads, writes the encoded RF18 channel value to both `RR_CFGCH` and `RR_CFGCH_V1`, and applies a CAV-specific LUT write.

RFK MLO control flows through `rtw8922a_rfk_mlo_ctrl()`. If DBCC is enabled, it maps `mlo_dbcc_mode` to a synthesizer power state via `rtw8922a_set_syn01()`. It then always reloads RFK channel tables with `rtw8922a_chlk_reload()`, which chooses management channels for path A/B, updates MCC cache entries, and calls `rtw8922a_chlk_ktbl_sel()` for each path.

Hardware initialization calls MLO control when DBCC is active, then performs PLL init through XTAL SI reads/writes. Pre-channel hooks power the relevant synthesizer combination before switching; post-channel hooks reapply RFK MLO control.

## Dependencies
The file depends on rtw89 channel, debug, MAC, PHY, register, and RTL8922A headers. It uses common helpers such as `rtw89_read_rf`, `rtw89_write_rf`, `rtw89_chip_chan_to_rf18_val`, `rtw89_phy_get_kpath`, `rtw89_phy_get_syn_sel`, `rtw89_mgnt_chan_get`, `rtw89_rfk_chan_lookup`, and firmware feature checks.

## Integration Points
`rtw8922a.c` calls these functions from chip operations for RFK hardware init and channel setup. The RFK table cache integrates with `rtwdev->rfk_mcc`, while DBCC/MLO behavior integrates with `rtwdev->dbcc_en` and `rtwdev->mlo_dbcc_mode`. TSSI tracking control is also used by the HAL reset sequence in the main chip file.

## Risks
RF read failures return `INV_RF_DATA`; the code warns and exits early, so failed RF access can leave a partial channel switch. DBCC/MLO mode mapping is central: selecting the wrong synthesizer power state can calibrate or program the wrong RF path. Firmware feature differences change the MCC table layout, so `RFK_PRE_NOTIFY_MCC_V1` negotiation must match firmware behavior.

## Test/Build Signals
Build signals include successful linkage of all exported RFK functions into `rtw8922a.c`. Runtime signals include successful channel switching on both paths, correct behavior across `MLO_2_PLUS_0_1RF`, `MLO_0_PLUS_2_1RF`, and `MLO_1_PLUS_1_1RF`, RFK debug logs without invalid RF18 warnings, and stable TSSI tracking after reset.
