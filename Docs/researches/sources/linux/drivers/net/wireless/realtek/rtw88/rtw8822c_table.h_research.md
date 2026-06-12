# Research: sources/linux/drivers/net/wireless/realtek/rtw88/rtw8822c_table.h

## Purpose
This header advertises the externally defined register-table blobs used by the RTL8822C rtw88 chip support. It is a declaration-only boundary between the chip logic and generated/static table data for MAC, baseband, AGC, RF, power-limit, DPK, and MP calibration programming.

## Important APIs/Data Structures
- `extern const struct rtw_table rtw8822c_mac_tbl`, `rtw8822c_agc_tbl`, `rtw8822c_bb_tbl`, `rtw8822c_rf_a_tbl`, and `rtw8822c_rf_b_tbl` are the main initialization tables consumed by chip setup.
- `rtw8822c_bb_pg_type0_tbl`, `rtw8822c_txpwr_lmt_type0_tbl`, and `rtw8822c_txpwr_lmt_type5_tbl` provide power-by-rate and regulatory limit data.
- `rtw8822c_dpk_afe_no_dpk_tbl`, `rtw8822c_dpk_afe_is_dpk_tbl`, `rtw8822c_dpk_mac_bb_tbl`, and `rtw8822c_array_mp_cal_init_tbl` support calibration flows.

## Control Flow
There is no executable control flow in this file. Runtime flow enters through chip-specific setup code that includes this header, assigns these `struct rtw_table` symbols into chip descriptors, and later calls common table loaders.

## Dependencies
The file depends on the rtw88 definition of `struct rtw_table`, normally provided through including chip/common headers before or around this header. It has only an include guard and no direct includes.

## Integration Points
The declarations are integrated with RTL8822C hardware specification objects and with table-loading helpers such as `rtw_load_table()`. The linker must find matching definitions in the RTL8822C table implementation.

## Risks
Because all symbols are external, missing or mismatched table definitions surface as build/link failures. Semantic risk is in table contents rather than this header: wrong power-limit or RF tables can cause regulatory, calibration, or bring-up failures while the C type contract still compiles.

## Test/Build Signals
Useful signals are successful module link for RTL8822C configs, chip initialization logs that show MAC/BB/RF table load completion, and RF calibration/power-limit behavior on RTL8822C PCI/SDIO/USB variants.
