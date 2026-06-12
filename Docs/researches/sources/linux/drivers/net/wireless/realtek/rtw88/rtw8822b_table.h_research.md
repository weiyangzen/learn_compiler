# Research: sources/linux/drivers/net/wireless/realtek/rtw88/rtw8822b_table.h

## Purpose
This header declares the external Realtek RTL8822B hardware table objects consumed by the `rtw88` 8822B implementation. It is a narrow declaration surface for MAC, AGC, baseband, RF, per-board power-gain, and transmit-power-limit tables, allowing bus-specific and chip-specific C files to reference generated/static table data without defining it here.

## Important APIs/Data Structures
- `struct rtw_table` is the central data structure referenced by every declaration. The definition is outside this file, but this file assumes the common table loader contract used by `rtw88`.
- `rtw8822b_mac_tbl`, `rtw8822b_agc_tbl`, and `rtw8822b_bb_tbl` represent initialization data for MAC, AGC, and baseband setup.
- `rtw8822b_bb_pg_type2_tbl`, `rtw8822b_bb_pg_type3_tbl`, and `rtw8822b_bb_pg_type5_tbl` expose board/RFE-dependent baseband power-gain tables.
- `rtw8822b_rf_a_tbl` and `rtw8822b_rf_b_tbl` expose per-RF-path initialization data.
- `rtw8822b_txpwr_lmt_type0_tbl`, `rtw8822b_txpwr_lmt_type2_tbl`, and `rtw8822b_txpwr_lmt_type5_tbl` expose transmit-power-limit tables for different regulatory or RFE configurations.

## Control Flow
There is no runtime control flow in this header. Its include guard prevents duplicate declarations, and the declarations are resolved at link time by corresponding table definition units. Runtime flow begins elsewhere when the chip-info structure or PHY setup path passes these `struct rtw_table` objects to the common `rtw88` table loader.

## Dependencies
This file depends on a visible declaration of `struct rtw_table` before use by translation units that include it. It also depends on matching object definitions with exactly these symbol names in the RTL8822B table implementation.

## Integration Points
The declarations integrate with the RTL8822B hardware specification and initialization paths, where chip-specific code selects MAC/BB/RF/power tables based on interface, RFE type, and calibration setup. The bus wrapper files in this group indirectly rely on these tables through `rtw8822b_hw_spec`, although they include `rtw8822b.h` rather than this table header directly.

## Risks
The main risk is declaration/definition drift: renaming, omitting, or changing the type of any table symbol will break builds or make chip initialization select the wrong data. Because table names encode RFE or power-limit type, accidental swaps can compile cleanly while causing bad RF behavior at runtime.

## Test/Build Signals
Useful build signals are successful compilation and linking of the `rtw88_8822b` family modules, with no unresolved `rtw8822b_*_tbl` symbols. Runtime confidence comes from successful RTL8822B probe and PHY table loading on PCIe, SDIO, or USB devices that use `rtw8822b_hw_spec`.
