# Research: sources/linux/drivers/net/wireless/realtek/rtw88/rtw8821a_table.h

## Purpose

This header declares the RTL8821A configuration tables and power sequences exported by `rtw8821a_table.c`. It forms the table interface used by `rtw8821a.c` to populate the chip descriptor and calibration/power-management metadata.

## Important APIs/Data Structures

- `rtw8821a_mac_tbl`, `rtw8821a_agc_tbl`, `rtw8821a_bb_tbl`, `rtw8821a_bb_pg_tbl`, `rtw8821a_rf_a_tbl`, and `rtw8821a_txpwr_lmt_tbl` are declared as `const struct rtw_table`.
- `card_enable_flow_8821a`, `enter_lps_flow_8821a`, and `card_disable_flow_8821a` are declared as arrays of constant pointers to `struct rtw_pwr_seq_cmd`.
- `rtw8821a_rtw_pwr_track_tbl` is declared as the thermal power-tracking table object.
- The file uses an include guard and contains no direct includes, relying on consumers to have rtw88 core types in scope.

## Control Flow

No control flow executes in this header. The declared power-flow arrays are walked by common rtw88 power sequencing, while table declarations are dereferenced by chip initialization and PHY code after `rtw8821a_hw_spec` links to them.

## Dependencies

The declarations depend on `struct rtw_table`, `struct rtw_pwr_seq_cmd`, and `struct rtw_pwr_track_tbl` from the rtw88 core. The definitions depend on `rtw8821a_table.c` being compiled and linked with the chip implementation.

## Integration Points

`rtw8821a.c` includes this header and references each exported table in its RFE definition and `rtw_chip_info`. The power flows declared here are used both for regular card enable/disable and for the RTL8821A-specific power-off path that enters LPS before common 88xxA shutdown.

## Risks

- The header is not self-contained, so compile correctness depends on include ordering.
- Adding a declaration here without a matching definition in `rtw8821a_table.c` will produce link errors.
- Removing or renaming a symbol breaks `rtw8821a.c` chip descriptor initialization.

## Test/Build Signals

The main build signal is successful compilation and linkage of the RTL8821A chip module and any bus wrapper that pulls it in. Runtime signals include chip initialization locating all table pointers, power transitions using the expected flow arrays, and thermal tracking finding `rtw8821a_rtw_pwr_track_tbl`.
