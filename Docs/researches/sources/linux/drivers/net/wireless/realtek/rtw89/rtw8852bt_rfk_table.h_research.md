# Research: sources/linux/drivers/net/wireless/realtek/rtw89/rtw8852bt_rfk_table.h

## Purpose

`rtw8852bt_rfk_table.h` declares the RFK table objects used by RTL8852BT TSSI calibration. It exposes table descriptors defined in `rtw8852bt_rfk_table.c` without exposing the underlying masked-write arrays.

## Important APIs and Data Structures

- All declarations are `extern const struct rtw89_rfk_tbl`.
- Declared table groups include TSSI system setup, path/band-specific system setup, initial TX power control, HE TB TX power control, DCK, DAC gain, path/band slope defaults, alignment defaults for 2G and 5G groups, and final slope controls.
- Path-specific naming uses `_a_` and `_b_`; band-specific naming uses `_2g_`, `_5g_`, `_5g1_`, `_5g2_`, and `_5g3_`.

## Control Flow

There is no runtime control flow. The header allows `rtw8852bt_rfk.c` to choose table objects and pass them to the RFK parser during TSSI setup and scan/alignment operations.

## Dependencies

The direct dependency is `phy.h`, which defines `struct rtw89_rfk_tbl` and the RFK parser-facing table contract.

## Integration Points

- `rtw8852bt_rfk.c` includes this header and references the declared table objects in TSSI setup helpers.
- `rtw8852bt_rfk_table.c` provides the definitions through `RTW89_DECLARE_RFK_TBL`.
- The table declarations form the explicit contract between calibration logic and static register programming data.

## Risks

- Header/source drift causes link failures if a table is declared but not defined or defined under a different name.
- Removing or renaming a table can break a specific path/band branch in TSSI setup.
- The header does not encode which table applies to which channel range; that policy lives in the RFK implementation.

## Test and Build Signals

- Build should catch unresolved table references and type mismatches.
- Runtime TSSI setup across both RF paths and each supported band group validates that every declared table needed by branch selection exists and is parseable.
- RFK parser errors or path-specific TX power anomalies are the practical signals for declaration/data misuse.
