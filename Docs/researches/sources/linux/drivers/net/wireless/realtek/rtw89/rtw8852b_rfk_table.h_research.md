# Research: sources/linux/drivers/net/wireless/realtek/rtw89/rtw8852b_rfk_table.h

## Purpose

`rtw8852b_rfk_table.h` is the public declaration header for RTL8852B RF calibration tables. It does not define calibration data itself; it exposes named `const struct rtw89_rfk_tbl` objects implemented by `rtw8852b_rfk_table.c`.

The header lets other RTL8852B driver code depend on table names without knowing the underlying `struct rtw89_reg5_def` arrays or the macro expansion used to build each table object.

## Important APIs and Data Structures

The exported API surface is a set of `extern const struct rtw89_rfk_tbl` declarations. Each object represents one RFK table sequence.

The table declarations are grouped by calibration purpose:

- `rtw8852b_afe_init_defs_tbl` for analog front-end initialization.
- `rtw8852b_check_addc_defs_a_tbl` and `rtw8852b_check_addc_defs_b_tbl` for path-specific ADDC checks.
- `rtw8852b_check_dadc_en_defs_[ab]_tbl` and `rtw8852b_check_dadc_dis_defs_[ab]_tbl` for path-specific DADC enable/disable checks.
- `rtw8852b_dack_s0_[123]_defs_tbl` and `rtw8852b_dack_s1_[123]_defs_tbl` for staged DACK sequences.
- `rtw8852b_dpk_afe_defs_tbl`, `rtw8852b_dpk_afe_restore_defs_tbl`, and `rtw8852b_dpk_kip_defs_tbl` for DPK support sequences.
- `rtw8852b_tssi_sys_defs_tbl` and path/band-specific TSSI system tables.
- `rtw8852b_tssi_init_txpwr_defs_[ab]_tbl` and HE TB variants for TSSI transmit-power initialization.
- `rtw8852b_tssi_dck_defs_[ab]_tbl` and `rtw8852b_tssi_dac_gain_defs_[ab]_tbl` for TSSI DCK and DAC gain setup.
- Path/band-specific TSSI slope and alignment tables, including full `all` and narrower `part` alignment variants.
- `rtw8852b_tssi_slope_defs_a_tbl` and `rtw8852b_tssi_slope_defs_b_tbl` for final path-specific slope programming.

The only data type named directly is `struct rtw89_rfk_tbl`, which is made visible through the included `phy.h`.

## Control Flow

This header contains no executable control flow. It provides declarations that allow other translation units to select and execute RFK tables.

The naming convention encodes intended flow decisions for callers. Suffixes such as `_a`, `_b`, `_2g`, `_5g`, `_5g1`, `_5g2`, `_5g3`, `_all`, `_part`, `_s0_1`, and `_s1_3` tell callers which table belongs to a path, band group, alignment mode, or calibration stage.

For staged tables, the header preserves the available sequence boundaries but does not enforce ordering. Any ordering requirement must be implemented by the consuming code that includes this header.

## Dependencies

The header uses an include guard named `__RTW89_8852B_RFK_TABLE_H__`.

It directly includes `"phy.h"` to obtain the `struct rtw89_rfk_tbl` declaration and any related RF calibration type definitions required by consumers of the table objects.

The declarations also depend on the companion C file providing matching definitions. Because these are `extern const` objects, mismatches surface at compile, link, or consumer build time depending on whether the declaration, definition, or use site is inconsistent.

## Integration Points

The primary integration point is inclusion by RTL8852B RF calibration implementation code that needs to reference these table objects. The header is also included by `rtw8852b_rfk_table.c` itself, tying the implementation file to the same public declarations used by consumers.

The exported object names are the stable contract. Callers integrate by selecting a table object and passing it to whatever RFK table execution path exists in the wider driver. From this header alone, that executor is not visible; only the table object type and names are exposed.

Path integration is explicit in `_a` and `_b` suffixes. Stage integration is explicit in DACK suffixes such as `_s0_1` and `_s1_2`. Band integration is explicit in `_2g`, `_5g`, and numbered 5 GHz group suffixes. Alignment mode integration is explicit in `_all` and `_part` suffixes.

## Risks

The biggest header-level risk is declaration drift. If a table is added, removed, renamed, or generated under a different symbol in the C file without updating this header, consumers will either be unable to compile/link or may continue using an obsolete table selection surface.

The declarations are numerous and strongly name-driven. A typo in a suffix can be hard to spot during review because many names differ only by path, band group, or `all` versus `part`.

This header gives no semantic documentation for when each table should be used. Callers must infer purpose from names and from the data definitions in the C file. That makes misuse possible if a caller selects a path B table for path A, a 2 GHz table for a 5 GHz channel, or a partial alignment table where full initialization was required.

The include dependency on `phy.h` is broad from this file's perspective. Any change that moves or renames `struct rtw89_rfk_tbl` must update this header and every consumer.

## Test and Build Signals

A successful compile of `rtw8852b_rfk_table.c` verifies that this header can be included by its implementation and that `struct rtw89_rfk_tbl` is visible.

A successful link of the RTL8852B driver objects verifies that every declared table used by consumers has a matching definition. If this header declares an object that is never referenced, a normal build may not catch a missing definition until a consumer starts using it.

Useful static validation is to compare the `extern const struct rtw89_rfk_tbl` declarations in this header against the `RTW89_DECLARE_RFK_TBL(...)` invocations in the C file. The expected naming relationship is the macro argument plus `_tbl`.

Runtime validation belongs to the consumers of these declarations. Meaningful signals include successful RF calibration execution for both paths, DACK stage sequencing, DPK setup/restore, TSSI setup across 2 GHz and 5 GHz variants, and correct selection of `all` versus `part` alignment tables.
