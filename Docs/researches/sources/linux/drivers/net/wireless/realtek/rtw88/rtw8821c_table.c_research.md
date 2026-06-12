# Research: sources/linux/drivers/net/wireless/realtek/rtw88/rtw8821c_table.c

## Purpose

`rtw8821c_table.c` is a declarative hardware-configuration payload for the Realtek RTL8821C rtw88 driver. It stores MAC, AGC, baseband, RF, per-rate power-group, and transmit-power-limit tables that the common PHY/table loader consumes during chip initialization and regulatory/power setup.

## Important APIs/data structures

- `rtw8821c_mac[]`: MAC register/value initialization stream.
- `rtw8821c_agc[]` and `rtw8821c_agc_btg_type2[]`: AGC gain table streams, including conditional markers embedded in the `u32` array format used by rtw88 PHY configuration.
- `rtw8821c_bb[]`: baseband register configuration stream.
- `rtw8821c_bb_pg_type0[]`: `struct rtw_phy_pg_cfg_pair` entries for baseband power-group programming.
- `rtw8821c_rf_a[]`: RF radio path A register stream.
- `rtw8821c_txpwr_lmt_type0[]`: `struct rtw_txpwr_lmt_cfg_pair` entries mapping band/rate/channel constraints to power limits.
- `RTW_DECL_TABLE_PHY_COND`, `RTW_DECL_TABLE_BB_PG`, `RTW_DECL_TABLE_RF_RADIO`, and `RTW_DECL_TABLE_TXPWR_LMT`: table-declaration macros that turn the local static arrays into externally usable `struct rtw_table` objects declared in the matching header.

## Control flow

This file has no runtime functions and no branching C control flow. Control is data-driven: chip setup code elsewhere references exported table descriptors, then common rtw88 PHY helpers iterate these arrays and write register or RF values. Conditional table tokens in the `u32` streams are interpreted by those helpers, not by code in this file.

## Dependencies

The file includes `main.h`, `phy.h`, and `rtw8821c_table.h`. It depends on rtw88 definitions for `u32`, `struct rtw_table`, PHY table declaration macros, `struct rtw_phy_pg_cfg_pair`, `struct rtw_txpwr_lmt_cfg_pair`, and RF path naming used by the declaration macros.

## Integration points

The generated table symbols are consumed by the RTL8821C chip description and PHY setup path. `rtw_phy_load_tables()` and related helpers use these descriptors to program MAC/BB/AGC/RF state. The power-group and transmit-power-limit tables integrate with rtw88 transmit-power calculation and regulatory limit enforcement for RTL8821C variants.

## Risks

- The arrays are long register scripts; a single bad address, value, ordering change, or conditional marker can prevent RF bring-up or degrade calibration.
- The RF table only declares path A, matching the one-stream RTL8821C design; accidental assumptions about path B would be wrong for this table.
- Power-limit entries are opaque numeric tuples, so mistakes are hard to review without hardware documentation and can affect compliance.
- Macro-generated symbol names must remain aligned with declarations in `rtw8821c_table.h`; renaming either side breaks linkage.

## Test/build signals

Build signals are mostly compile/link oriented: the file should compile under the rtw88 driver build, and the generated table symbols must satisfy references from the RTL8821C chip data. Runtime signals require hardware: successful table load, channel changes, calibration, association, and transmit-power behavior on RTL8821C devices.
