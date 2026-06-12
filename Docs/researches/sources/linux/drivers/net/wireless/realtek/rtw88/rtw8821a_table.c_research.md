# Research: sources/linux/drivers/net/wireless/realtek/rtw88/rtw8821a_table.c

## Purpose

This file contains the RTL8821A static configuration data consumed by the rtw88 PHY, power, and regulatory code. It defines register programming tables for MAC, AGC, baseband, RF path A, baseband power-by-rate/page data, transmit-power limits, power-state transition sequences, and thermal power-tracking curves.

## Important APIs/Data Structures

- Raw `u32` arrays such as `rtw8821a_mac`, `rtw8821a_agc`, `rtw8821a_bb`, and `rtw8821a_rf_a` hold register/value programming payloads.
- `RTW_DECL_TABLE_PHY_COND`, `RTW_DECL_TABLE_RF_RADIO`, and `RTW_DECL_TABLE_TXPWR_LMT` wrap raw arrays into exported `struct rtw_table` objects declared in `rtw8821a_table.h`.
- `rtw8821a_bb_pg` is an array of `struct rtw_phy_pg_cfg_pair` for per-rate/per-path power group data.
- `rtw8821a_txpwr_lmt` is an array of `struct rtw_txpwr_lmt_cfg_pair` covering regulatory/channel/rate bandwidth combinations.
- Power transition arrays include `trans_carddis_to_cardemu_8821a`, `trans_cardemu_to_act_8821a`, `trans_act_to_lps_8821a`, `trans_act_to_cardemu_8821a`, and `trans_cardemu_to_carddis_8821a`.
- Public flow arrays `card_enable_flow_8821a`, `enter_lps_flow_8821a`, and `card_disable_flow_8821a` compose the transition arrays for the core power sequencer.
- `rtw8821a_rtw_pwr_track_tbl` maps 2 GHz/5 GHz, CCK/OFDM, path A/B-style labels, and positive/negative thermal deltas to power-tracking offset tables.

## Control Flow

The file itself is declarative. During chip initialization, `rtw_phy_load_tables` and related rtw88 helpers walk the exported `struct rtw_table` objects and write the encoded MAC/BB/AGC/RF settings. During power transitions, common power-sequence code walks the `card_enable_flow_8821a`, `enter_lps_flow_8821a`, and `card_disable_flow_8821a` arrays until a `NULL` flow pointer and per-flow `RTW_PWR_CMD_END` entries. During thermal tracking, common PHY power-tracking code indexes `rtw8821a_rtw_pwr_track_tbl` according to band, rate family, RF path, and measured delta.

## Dependencies

The file includes `main.h`, `phy.h`, and `rtw8821a_table.h`, giving it access to table declaration macros, power sequence command definitions, bit macros, and rtw88 table types. It is consumed by `rtw8821a.c` through the table header and by any chip descriptor that references the exported symbols.

## Integration Points

`rtw8821a.c` wires these tables into `rtw8821a_hw_spec`: `.mac_tbl`, `.agc_tbl`, `.bb_tbl`, `.rf_tbl`, the RFE definition's `.phy_pg_tbl`, `.txpwr_lmt_tbl`, and `.pwr_track_tbl`, plus the chip `.pwr_on_seq` and `.pwr_off_seq`. The USB wrapper indirectly depends on this file because `rtw8821a_hw_spec` points into it.

## Risks

- This is hardware programming data with many raw numeric values; errors usually compile cleanly but can cause silent RF, calibration, throughput, or regulatory failures.
- Power sequence entries are interface-mask specific for USB, PCI, and SDIO; changing a step can regress only one transport.
- Transmit-power limits contain sentinel-like `63` values in many combinations; consumers must interpret them consistently as maximum/invalid/unlimited according to rtw88 conventions.
- The file only defines RF path A for a 1T1R chip; code expecting additional RF paths must use chip metadata correctly.
- Power-tracking arrays must remain exactly `RTW_PWR_TRK_TBL_SZ` long and semantically aligned with common thermal tracking logic.

## Test/Build Signals

Build signals include successful expansion of table macros and link resolution for all symbols declared by `rtw8821a_table.h`. Runtime signals include successful table loading without unsupported-condition warnings, correct power-on/off/LPS sequencing across USB and any shared 88xxA paths, expected transmit-power programming per regulatory domain, and stable thermal power tracking without out-of-bounds or missing-table behavior.
