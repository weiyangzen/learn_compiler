# Research: sources/linux/drivers/net/wireless/realtek/rtw88/rtw8703b_tables.c

## Purpose

`rtw8703b_tables.c` contains static register programming tables for RTL8703B MAC, AGC, baseband, RF path A, baseband power-by-rate, and transmit-power limits. These tables are data inputs to the common `rtw88` PHY table loader and are referenced by `rtw8703b_hw_spec`.

## Important APIs/Data Structures

- `rtw8703b_bb_pg[]` holds baseband power-group entries declared with `RTW_DECL_TABLE_BB_PG`.
- `rtw8703b_txpwr_lmt[]` defines regulatory/bandwidth/rate/channel transmit-power limits and is declared with `RTW_DECL_TABLE_TXPWR_LMT`.
- `rtw8703b_mac[]`, `rtw8703b_agc[]`, `rtw8703b_bb[]`, and `rtw8703b_rf_a[]` are raw register/value tables declared through `RTW_DECL_TABLE_PHY_COND`, `RTW_DECL_TABLE_AGC`, `RTW_DECL_TABLE_BB`, and `RTW_DECL_TABLE_RF_RADIO`.
- The generated `const struct rtw_table` objects are exported by name through the declaration macros and included by `rtw8703b_tables.h`.

## Control Flow

This file has no procedural control flow. At runtime, `rtw8703b_phy_set_param()` calls common table loading, and the common loader iterates these arrays in the order encoded by the generated `struct rtw_table` metadata. Conditional table macros allow the shared loader to interpret chip/cut/platform conditions where present.

## Dependencies

The file depends on `main.h` for `struct rtw_table`-related types, `phy.h` for declaration macros and table loaders, and `rtw8703b_tables.h` for external symbol consistency. Power-limit entries must align with regulatory IDs returned by `regd.c` and fallback logic from `rtw_regd_has_alt()`.

## Integration Points

`rtw8703b.c` references the generated table objects through `rtw8703b_hw_spec` fields: `.mac_tbl`, `.agc_tbl`, `.bb_tbl`, `.rf_tbl`, and the RFE definition's `.phy_pg_tbl` and `.txpwr_lmt_tbl`. The transmit-power limit table integrates with regulatory handling and channel/rate power calculations. The RF table initializes only path A, consistent with 8703B's 1T1R behavior.

## Risks

- Table content is mostly opaque hardware data; transcription errors are difficult to detect at compile time.
- Power-limit table mistakes can create compliance or connectivity problems.
- The table order may be significant, especially for RF/BB initialization and repeated writes to the same address.
- The file contains large arrays with little semantic labeling, so review must compare against known-good vendor data or hardware validation.

## Test/Build Signals

Build validates macro expansion and symbol availability for `rtw8703b_hw_spec`. Runtime signals include successful PHY table loading, expected TX power per regulatory domain, stable scan/connect behavior, and no RF init/calibration failures on RTL8703B hardware.
