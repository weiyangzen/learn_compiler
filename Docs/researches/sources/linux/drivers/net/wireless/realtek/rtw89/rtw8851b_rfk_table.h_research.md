# Research: sources/linux/drivers/net/wireless/realtek/rtw89/rtw8851b_rfk_table.h

## Purpose

This header is the public declaration surface for RTW8851B RF calibration tables. It does not define calibration data itself; it exposes the `struct rtw89_rfk_tbl` objects generated in `rtw8851b_rfk_table.c` so other RTW8851B RFK code can select and execute the correct table for DACK/DADCK, IQK, TSSI, and NCTL post-calibration flows.

## Important APIs and Data Structures

- Include guard: `__RTW89_8851B_RFK_TABLE_H__` prevents duplicate declarations.
- `#include "phy.h"` supplies the `struct rtw89_rfk_tbl` type used by all declarations.
- Every declaration has the form `extern const struct rtw89_rfk_tbl <name>_tbl;`.
- The symbol names mirror the static array names in the C file after `RTW89_DECLARE_RFK_TBL(name)` adds the `_tbl` exported object.

The declared API surface is:

- DACK/DADCK tables: `rtw8851b_dadck_setup_defs_tbl`, `rtw8851b_dadck_post_defs_tbl`, `rtw8851b_dack_s0_1_defs_tbl`, `rtw8851b_dack_s0_2_defs_tbl`, and `rtw8851b_dack_manual_off_defs_tbl`.
- IQK tables: `rtw8851b_iqk_rxclk_80_defs_tbl`, `rtw8851b_iqk_rxclk_others_defs_tbl`, `rtw8851b_iqk_txk_2ghz_defs_tbl`, `rtw8851b_iqk_txk_5ghz_defs_tbl`, `rtw8851b_iqk_afebb_restore_defs_tbl`, `rtw8851b_iqk_macbb_defs_tbl`, and `rtw8851b_iqk_macbb_bh_defs_tbl`.
- TSSI tables: `rtw8851b_tssi_sys_defs_tbl`, `rtw8851b_tssi_sys_a_defs_2g_tbl`, `rtw8851b_tssi_sys_a_defs_5g_tbl`, `rtw8851b_tssi_init_txpwr_defs_a_tbl`, `rtw8851b_tssi_init_txpwr_he_tb_defs_a_tbl`, `rtw8851b_tssi_dck_defs_a_tbl`, `rtw8851b_tssi_dac_gain_defs_a_tbl`, `rtw8851b_tssi_slope_a_defs_2g_tbl`, `rtw8851b_tssi_slope_a_defs_5g_tbl`, `rtw8851b_tssi_align_a_2g_defs_tbl`, `rtw8851b_tssi_align_a_5g_defs_tbl`, `rtw8851b_tssi_slope_defs_a_tbl`, `rtw8851b_tssi_track_defs_a_tbl`, and `rtw8851b_tssi_mv_avg_defs_a_tbl`.
- NCTL post table: `rtw8851b_nctl_post_defs_tbl`.

## Control Flow

This header contains no executable control flow. Its role in runtime control flow is indirect: calibration code includes the header, chooses one or more declared table objects, and passes them to the RFK table executor. Selection is expected to depend on calibration stage, band, bandwidth, or transmit-power tracking state.

Because all objects are declared `const`, consumers should treat table contents as immutable hardware-programming recipes. The sequencing guarantees live in the C file arrays and in the executor that walks each table.

## Dependencies

- Direct dependency: `phy.h` for `struct rtw89_rfk_tbl`.
- Source dependency: `rtw8851b_rfk_table.c` must define every declared symbol through `RTW89_DECLARE_RFK_TBL(...)`.
- Build dependency: any object file including this header must be linked with the object containing the matching table definitions.
- Hardware dependency: symbol names encode RTW8851B-specific RF calibration behavior and are not generic rtw89 table names.

## Integration Points

This header is the stable handoff between RFK table data and RTW8851B calibration logic. It lets other driver files reference table objects without knowing the underlying `struct rtw89_reg5_def` arrays or macro-generated wrapper details.

Expected integration points include:

- DACK/DADCK routines using setup, per-stage, manual-off, and post tables.
- IQK routines selecting RX clock setup for 80 MHz or other bandwidths and TXK setup for 2 GHz or 5 GHz.
- TSSI routines selecting system setup, per-band system data, TX power initialization, HE TB overrides, DCK, DAC gain reset, slope/alignment, tracking, and moving-average configuration.
- NCTL or post-RFK routines applying the final post table.

## Risks

- Header/source drift is the primary maintenance risk. Adding, renaming, or deleting a table in the C file without updating this header will produce missing-symbol or unused-interface problems.
- The declarations expose many similarly named band-specific tables. Misreading `_2g`, `_5g`, `_80`, or `_others` suffixes in callers can route hardware through the wrong calibration constants.
- The header includes `phy.h` rather than a narrower forward declaration. If `phy.h` changes broadly, this header's users may inherit additional rebuild or dependency churn.
- Since these are extern declarations only, the compiler cannot verify that the declared table contents match the semantic use expected by a caller.

## Test and Build Signals

- Compilation verifies that `struct rtw89_rfk_tbl` is visible and that including this header is syntactically valid.
- Linking verifies that every referenced `rtw8851b_*_tbl` symbol has a definition in `rtw8851b_rfk_table.c`.
- A simple consistency check is to compare the header's `extern const struct rtw89_rfk_tbl ...;` list with the C file's `RTW89_DECLARE_RFK_TBL(...)` list.
- Driver runtime validation depends on higher-level RFK paths successfully applying these table symbols during DACK, IQK, TSSI, and NCTL post-calibration flows.
- No standalone unit tests are implied by this header; the meaningful signals are build/link success and hardware calibration behavior on RTW8851B devices.
