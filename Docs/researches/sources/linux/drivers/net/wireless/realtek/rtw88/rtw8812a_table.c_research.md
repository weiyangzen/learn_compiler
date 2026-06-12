# Research: sources/linux/drivers/net/wireless/realtek/rtw88/rtw8812a_table.c

## Purpose
This file is the RTL8812A declarative hardware table store. It provides MAC, AGC, BB, RF, TX power limit, power-sequence, and thermal power tracking tables consumed by `rtw8812a.c` and the rtw88 PHY/power helpers.

## Important APIs/Data Structures
The file defines static register/value arrays such as `rtw8812a_mac`, `rtw8812a_agc`, `rtw8812a_agc_diff_lb`, `rtw8812a_agc_diff_hb`, `rtw8812a_bb`, `rtw8812a_rf_a`, and `rtw8812a_rf_b`, then exports them through `RTW_DECL_TABLE_PHY_COND()` or `RTW_DECL_TABLE_RF_RADIO()`. It defines BB power-gain pairs in `rtw8812a_bb_pg` and `rtw8812a_bb_pg_rfe3`, TX power limits in `rtw8812a_txpwr_lmt`, power-sequence command arrays, and two `struct rtw_pwr_track_tbl` exports: `rtw8812a_rtw_pwr_track_tbl` and `rtw8812a_rtw_pwr_track_rfe3_tbl`.

## Control Flow
There is no procedural runtime logic beyond table macro expansion. Control is data-driven: the core calls `rtw_load_table()` on exported `struct rtw_table` objects, power helpers walk `card_enable_flow_8812a`, `enter_lps_flow_8812a`, or `card_disable_flow_8812a`, and power tracking code indexes the positive/negative swing delta arrays by band, path, and thermal delta. Conditional table markers embedded in the arrays are interpreted by the rtw88 PHY configuration helpers.

## Dependencies
The file includes `main.h`, `phy.h`, and `rtw8812a_table.h`. It depends on rtw88 table macros, `struct rtw_phy_pg_cfg_pair`, `struct rtw_txpwr_lmt_cfg_pair`, `struct rtw_pwr_seq_cmd`, `struct rtw_pwr_track_tbl`, `RTW_PWR_*` command constants, and `RTW_PWR_TRK_TBL_SZ`. It is tightly coupled to register programming expectations in `rtw8812a.c`.

## Integration Points
`rtw8812a_hw_spec` references `rtw8812a_mac_tbl`, `rtw8812a_agc_tbl`, `rtw8812a_bb_tbl`, `rtw8812a_rf_a_tbl`, `rtw8812a_rf_b_tbl`, `rtw8812a_bb_pg_tbl`, `rtw8812a_bb_pg_rfe3_tbl`, and `rtw8812a_txpwr_lmt_tbl`. `rtw8812a_power_off()` uses `enter_lps_flow_8812a`, while chip power-on/off metadata uses `card_enable_flow_8812a` and `card_disable_flow_8812a`. RFE definitions select between the normal and RFE3 power tracking tables.

## Risks
Table entries are opaque hardware programming data, so errors often compile cleanly but appear as RF bring-up, calibration, regulatory, or throughput failures. Conditional table markers must match the parser expected by `RTW_DECL_TABLE_*` macros. Power-sequence arrays must terminate correctly with `RTW_PWR_CMD_END` and top-level `NULL` sentinels. Power tracking arrays must have `RTW_PWR_TRK_TBL_SZ`-compatible lengths.

## Test/Build Signals
Build signals are successful macro expansion and availability of all exported table symbols declared in `rtw8812a_table.h`. Runtime signals include successful MAC/BB/RF table loading, working power transitions, valid TX power limit application, and stable thermal power tracking for normal and RFE3 devices. Failures may show as firmware bring-up errors, RF path silence, poor sensitivity, or invalid TX power behavior rather than direct exceptions.
