# Research: sources/linux/drivers/net/wireless/realtek/rtlwifi/rtl8192de/table.c

## Purpose
`table.c` contains RTL8192DE static hardware programming tables. These arrays encode MAC, PHY, RF, power-index, and AGC register/value sequences that `phy.c` consumes during initialization and band-specific reconfiguration.

## Important APIs and Data Structures
The file exports global `u32` arrays: `rtl8192de_phy_reg_2tarray`, `rtl8192de_phy_reg_array_pg`, `rtl8192de_radioa_2tarray`, `rtl8192de_radiob_2tarray`, `rtl8192de_radioa_2t_int_paarray`, `rtl8192de_radiob_2t_int_paarray`, `rtl8192de_mac_2tarray`, `rtl8192de_agctab_array`, `rtl8192de_agctab_5garray`, and `rtl8192de_agctab_2garray`. Each array length is defined in `table.h`.

## Control Flow
This file has no branches or functions. Control is data-driven: `phy.c` iterates arrays by pairs for register writes or by triples for PG power-index offsets. MAC tables are byte-written, BB/AGC tables are written through BB helpers, RF tables through RF helpers, and PG tables through power-index storage helpers.

## Dependencies
The file includes `<linux/types.h>` and `table.h`. Its only direct dependency is that the array definitions match the lengths and declarations in `table.h`. Runtime consumers depend on register constants and write helper semantics from `phy.c`, not from this file.

## Integration Points
`rtl92d_phy_mac_config()` loads `rtl8192de_mac_2tarray`. `_rtl92d_phy_config_bb_with_headerfile()` loads `rtl8192de_phy_reg_2tarray` and one AGC table depending on MAC index and band. `_rtl92d_phy_config_bb_with_pgheaderfile()` reads `rtl8192de_phy_reg_array_pg`. `rtl92d_phy_config_rf_with_headerfile()` selects radio A/B arrays and internal-PA variants according to EFUSE state.

## Risks
The arrays are opaque hardware data. A wrong value, wrong ordering, or length mismatch can silently break initialization, RF sensitivity, power calibration, or band operation. Since consumers step by fixed widths, any odd-length pair table or non-multiple-of-three PG table is structurally unsafe. The data is not self-validating and relies on hardware testing.

## Test and Build Signals
Build-time signals are matching external definitions and no array-size mismatches. Runtime signals include successful MAC/BB/RF initialization, correct AGC behavior on both bands, stable transmit power, and no BB/RF config failure messages during bring-up.
