# Research: sources/linux/drivers/net/wireless/realtek/rtw88/rtw8723d_table.c

## Purpose

`rtw8723d_table.c` stores static register and power tables for RTL8723D. It provides MAC, AGC, baseband, baseband power-by-rate, RF path A, and transmit-power-limit tables consumed by the common `rtw88` table loader and referenced from `rtw8723d_hw_spec`.

## Important APIs/Data Structures

- `rtw8723d_mac[]` contains MAC initialization register/value pairs and is declared with `RTW_DECL_TABLE_PHY_COND`.
- `rtw8723d_agc[]` contains AGC programming values and is declared with `RTW_DECL_TABLE_AGC`.
- `rtw8723d_bb[]` contains baseband initialization values and is declared with `RTW_DECL_TABLE_BB`.
- `rtw8723d_bb_pg[]` contains power-by-rate/baseband power-group entries and is declared with `RTW_DECL_TABLE_BB_PG`.
- `rtw8723d_rf_a[]` contains RF path A initialization and is declared with `RTW_DECL_TABLE_RF_RADIO`.
- `rtw8723d_txpwr_lmt[]` contains regulatory, bandwidth, rate-section, channel, and power-limit tuples declared with `RTW_DECL_TABLE_TXPWR_LMT`.

## Control Flow

There is no procedural flow in the file. Runtime flow occurs when `rtw8723d_phy_set_param()` invokes common table loading through pointers stored in `rtw8723d_hw_spec`. The loader iterates each table and writes registers in table order, interpreting declaration metadata supplied by the `RTW_DECL_TABLE_*` macros.

## Dependencies

The file depends on `main.h`, `phy.h`, and `rtw8723d_table.h`. Power-limit entries depend on regulatory IDs selected by `regd.c`; power-by-rate entries must match common power-index code in shared PHY logic. The table declaration macros define the generated `struct rtw_table` objects used elsewhere.

## Integration Points

`rtw8723d.c` assigns these table objects into chip-info fields and RFE definitions: `.mac_tbl`, `.agc_tbl`, `.bb_tbl`, `.rf_tbl`, `.phy_pg_tbl`, and `.txpwr_lmt_tbl`. The transmit-power limit table integrates with regulatory and channel power calculations, while MAC/BB/RF tables are required during PHY initialization.

## Risks

- Register tables are hardware calibration data; incorrect values may compile cleanly but cause probe, RF, sensitivity, or power-limit failures.
- Table order and repeated writes matter for hardware programming.
- Regulatory power-limit mistakes are compliance-sensitive.
- Large arrays are hard to review manually, so accidental formatting or value changes need hardware/vendor-data comparison.

## Test/Build Signals

Build signals are macro expansion and symbol resolution for all declared tables. Runtime signals include successful table loading, stable PHY initialization, correct transmit-power behavior across channels/rates/regulatory domains, and normal scan/connect throughput on RTL8723D hardware.
