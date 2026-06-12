# Research: sources/linux/drivers/net/wireless/realtek/rtw88/rtw8821c_table.h

## Purpose

`rtw8821c_table.h` declares the RTL8821C hardware-configuration table descriptors produced by `rtw8821c_table.c`. It is the narrow interface that lets chip-description code refer to MAC, AGC, baseband, RF, power-group, and transmit-power-limit tables without exposing the underlying static arrays.

## Important APIs/data structures

- Include guard `__RTW8821C_TABLE_H__` protects repeated inclusion.
- `extern const struct rtw_table rtw8821c_mac_tbl`
- `extern const struct rtw_table rtw8821c_agc_tbl`
- `extern const struct rtw_table rtw8821c_agc_btg_type2_tbl`
- `extern const struct rtw_table rtw8821c_bb_tbl`
- `extern const struct rtw_table rtw8821c_bb_pg_type0_tbl`
- `extern const struct rtw_table rtw8821c_rf_a_tbl`
- `extern const struct rtw_table rtw8821c_txpwr_lmt_type0_tbl`

## Control flow

There is no executable control flow. The header participates in compile-time symbol binding: users include it, then assign the declared `struct rtw_table` objects into chip metadata or pass them to common PHY/power helpers.

## Dependencies

The header assumes `struct rtw_table` has already been declared by the including translation unit, typically through rtw88 core headers. It is paired with `rtw8821c_table.c`, whose declaration macros define the symbols named here.

## Integration points

RTL8821C chip information code can include this header to wire the table descriptors into the chip's `struct rtw_chip_info`. Common loader code then consumes those descriptors indirectly through chip metadata.

## Risks

- This header does not include the type definition for `struct rtw_table`; include order must provide it.
- Any mismatch between these `extern` declarations and macro-generated definitions in `rtw8821c_table.c` becomes a build or link failure.
- The header does not encode table semantics, so users must know which descriptor belongs in which chip-info field.

## Test/build signals

The main signal is a successful rtw88 build with no unresolved `rtw8821c_*_tbl` symbols. Runtime validation comes indirectly from RTL8821C initialization reaching table load without missing or wrong descriptors.
