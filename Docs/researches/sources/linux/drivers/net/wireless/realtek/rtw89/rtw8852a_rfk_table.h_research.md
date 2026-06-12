# Research: sources/linux/drivers/net/wireless/realtek/rtw89/rtw8852a_rfk_table.h

## Purpose

`rtw8852a_rfk_table.h` is the public declaration header for RTL8852A RF calibration table data. It exposes the `struct rtw89_rfk_tbl` symbols defined by `rtw8852a_rfk_table.c` so RFK and PHY code can execute chip-specific calibration register sequences.

The header contains no implementation logic. Its main responsibility is to keep a stable list of table names for TSSI, DACK/ADDCK/DADC, DPK, and IQK workflows.

## Important APIs and Data Structures

The only exported data type used directly by this header is `struct rtw89_rfk_tbl`, made visible through `#include "phy.h"`.

The declarations are grouped by function through naming rather than comments:

- `rtw8852a_tssi_*_tbl` symbols cover TSSI system setup, band-specific overrides, TX power control, HE TB control, DCK, DAC gain, slope calibration, RF gap, tracking, moving average, PAK, enable, disable, and tracking operations.
- `rtw8852a_rfk_afe_init_defs_tbl` and `rtw8852a_rfk_dack_reload_defs_{a,b}_tbl` cover AFE initialization and DACK reload per path.
- `rtw8852a_rfk_check_addc_*`, `rtw8852a_rfk_addck_*`, and `rtw8852a_rfk_check_dadc_*` expose ADDC/ADDCK/DADC check, trigger, and restore sequences.
- `rtw8852a_rfk_dack_defs_{f,m,r}_{a,b}_tbl` expose staged DACK sequences for path A and path B.
- `rtw8852a_rfk_dpk_*_tbl` expose DPK BB/AFE set/restore, loopback RXIQK, and PAS read sequences.
- `rtw8852a_rfk_iqk_*_tbl` expose IQK set/restore sequences for non-DBCC path01 and DBCC path0/path1 modes.

Every declaration is an `extern const struct rtw89_rfk_tbl`, so consumers should treat these as immutable table descriptors.

## Control Flow

This header does not execute code. It participates in control flow by making named table descriptors available to calibration code:

1. A source file includes this header.
2. The caller selects a table based on chip state such as RF path, band, calibration phase, or DBCC mode.
3. The caller passes the selected `struct rtw89_rfk_tbl` to the generic RFK table executor.
4. The executor walks the underlying table data defined in the C file.

The header's declaration order broadly follows the calibration data order in the C file: TSSI first, then AFE/DACK/ADDCK/DADC, then DPK, then IQK set/restore. This makes manual comparison with the definitions straightforward.

## Dependencies

The direct dependency is `phy.h`, required for `struct rtw89_rfk_tbl` and the RFK table infrastructure. The include guard `__RTW89_8852A_RFK_TABLE_H__` prevents duplicate declarations.

The header also depends on the companion C file defining matching symbols through `RTW89_DECLARE_RFK_TBL(<base_name>)`. The generated names must match the `extern` declarations exactly, including the `_tbl` suffix.

There are no Linux kernel header dependencies in this file beyond whatever `phy.h` provides transitively. The header declares data only and does not require function prototypes, inline helpers, or macros of its own.

## Integration Points

The header is the integration boundary between RTL8852A RFK data and the rest of the driver. RFK/PHY implementation files can include it and refer to concrete table symbols without knowing the array contents or register-operation encoding.

Its symbol set divides integration by calibration task:

- TSSI code can select system, band, path, enable/disable, PAK, slope, and tracking tables.
- DACK/ADDCK/DADC code can select path-specific reset, trigger, check, reload, and restore tables.
- DPK code can select path-specific and combined A/B BB/AFE setup, restore, loopback RXIQK, and PAS read tables.
- IQK code can select non-DBCC or DBCC path setup and restore tables.

The header also creates a maintenance contract with the C file. Adding a new table intended for external use requires both a definition in the C file and an extern declaration here; deleting or renaming a table requires updating all consumers.

## Risks

Header-definition drift is the main risk. If this header declares a table that the C file does not define, linking fails. If the C file defines a table that is not declared here, intended callers may be unable to use it without adding ad hoc declarations elsewhere.

The long flat list is vulnerable to naming mistakes. Many symbols differ only by path (`_a`, `_b`), band (`_2g`, `_5g`), mode (`dbcc`, `nondbcc`), or stage (`set`, `restore`, `reset`, `trigger`). A typo can route a caller to the wrong calibration sequence if it still names a valid symbol.

Because all exports share the same `struct rtw89_rfk_tbl` type, the compiler cannot enforce that a caller uses a TSSI table only in a TSSI context or a DPK restore table only after matching setup. Correctness depends on call-site selection logic outside this header.

Changing the include from `phy.h` or moving the RFK type would affect every consumer of this header. The header should remain lightweight because it is likely included by calibration implementation code.

## Test and Build Signals

Build signals:

- A driver build should validate that `struct rtw89_rfk_tbl` is visible from `phy.h` and that all extern declarations match definitions generated in `rtw8852a_rfk_table.c`.
- Link or modpost failures are useful signals for missing, renamed, or incorrectly generated table symbols.
- Compiler warnings about duplicate or incompatible declarations would indicate header synchronization problems.

Runtime signals:

- Runtime validation comes from callers executing the declared tables successfully during TSSI, DACK, ADDCK, DADC, DPK, and IQK workflows.
- Path A/B, 2 GHz/5 GHz, DBCC/non-DBCC, and enable/disable tracking paths should all be exercised to prove that the right symbols are selected.

No tests were run for this report; the work was limited to source inspection of `sources/linux/drivers/net/wireless/realtek/rtw89/rtw8852a_rfk_table.h`.
