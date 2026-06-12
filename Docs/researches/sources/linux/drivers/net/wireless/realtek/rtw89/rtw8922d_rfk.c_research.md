# Research: sources/linux/drivers/net/wireless/realtek/rtw89/rtw8922d_rfk.c

## Purpose
This file implements RTL8922D RF calibration support. It supplies a post-NCTL RFK table, controls TSSI tracking, programs RF channel/bandwidth registers, manages RF synthesizer power for DBCC/MLO states, reloads RFK channel tables, initializes RFK hardware, and performs thermal-triggered LCK tracking.

## Important APIs/Data Structures
- `rtw8922d_nctl_post_defs_tbl`: generated from `rtw8922d_nctl_post_defs` and attached to the chip descriptor.
- `rtw8922d_tssi_cont_en_phyidx()`: path-aware TSSI continuous tracking control.
- `rtw8922d_set_channel_rf()`: public wrapper for `rtw8922d_ctl_band_ch_bw()`.
- `_rf_syn_pow` and `rtw8922d_get_syn_pow()`: local mapping from MLO/DBCC mode to synthesizer state.
- `rtw8922d_rfk_mlo_ctrl()`: public MLO RFK control that sets synthesizer state and reloads channel tables.
- `rtw8922d_lck_track()`: local oscillator calibration tracker using a thermal delta threshold of 16.

## Control Flow
RF channel setup writes the encoded RF18 value to the selected synthesizer path. It disables reserved RF state, sets `RR_MOD`, writes `RR_CFGCH`, waits, restores reserved state, and writes `RR_CFGCH_V1`.

MLO RFK control computes synthesizer power from `mlo_dbcc_mode`, applies it when DBCC is enabled, and reloads channel-table selections. Reloading chooses management channels for path A/B, looks up or updates `rtwdev->rfk_mcc.data`, and programs BB/RF KTBL selection registers for each path.

LCK tracking reads thermal values per path. If any path changes by at least `RTW8922D_LCK_TH`, `_lck()` selects the active RF paths based on synthesizer state, saves RF registers, triggers LCK, restores state, and records new thermal baselines.

## Dependencies
The file depends on rtw89 channel, debug, PHY, register, and 8922D headers. It uses helpers such as `rtw89_phy_get_syn_sel`, `rtw89_chip_chan_to_rf18_val`, `rtw89_mgnt_chan_get`, `rtw89_rfk_chan_lookup`, RF read/write helpers, and debug categories for RFK/RFK tracking.

## Integration Points
`rtw8922d.c` calls these functions from RFK hardware initialization, channel switch pre/post hooks, HAL reset TSSI tracking control, and periodic RFK tracking. `rtw8922d_chip_info` uses the declared post-NCTL table. The MCC data in `rtwdev->rfk_mcc` is shared with firmware/RFK notification paths.

## Risks
Wrong synthesizer state can trigger LCK or RF channel programming on the wrong path. The `mlo_linking` branch in KTBL selection is currently hardcoded false, so future linking behavior would require code changes. Thermal-triggered LCK depends on baseline initialization; stale or zeroed baselines can cause unexpected early LCK. RF register sequences are timing-sensitive due to `fsleep()` waits.

## Test/Build Signals
Build signals include successful generation/linkage of `rtw8922d_nctl_post_defs_tbl` and all public RFK functions. Runtime signals include RFK debug logs showing channel table reloads without index warnings, channel switches with correct RF18 values, TSSI tracking restored after reset, and LCK only firing when thermal delta reaches the intended threshold.
