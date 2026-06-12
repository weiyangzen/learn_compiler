# Research: sources/linux/drivers/net/wireless/realtek/rtw88/rtw8703b_tables.h

## Purpose

`rtw8703b_tables.h` declares the `struct rtw_table` objects generated from RTL8703B table arrays. It is the small public interface between table data in `rtw8703b_tables.c` and chip setup in `rtw8703b.c`.

## Important APIs/Data Structures

- `rtw8703b_bb_pg_tbl` for baseband power-group configuration.
- `rtw8703b_txpwr_lmt_tbl` for regulatory transmit-power limits.
- `rtw8703b_mac_tbl`, `rtw8703b_agc_tbl`, and `rtw8703b_bb_tbl` for MAC/AGC/BB initialization.
- `rtw8703b_rf_a_tbl` for RF path A initialization.

## Control Flow

The header has no runtime flow. Consumers store these table pointers in `rtw_chip_info`, after which common loader code iterates the tables during PHY initialization and power-limit setup.

## Dependencies

The declarations require `struct rtw_table` to be visible from included driver headers. This header intentionally does not include `main.h`, so including files must provide the type context.

## Integration Points

`rtw8703b.c` includes this header and assigns the table symbols into `rtw8703b_hw_spec` and its RFE definitions. The common PHY infrastructure then consumes the tables indirectly through those pointers.

## Risks

- A declaration/name mismatch with `rtw8703b_tables.c` breaks link-time symbol resolution.
- Adding a table in the C file without declaring it here prevents normal chip integration.
- Since this file only declares tables, it cannot validate whether the table contents match RTL8703B hardware needs.

## Test/Build Signals

Successful compilation and linking of the 8703B module are the main signals. Runtime validation is indirect through table load success and normal device operation.
