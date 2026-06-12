# Research: sources/linux/drivers/net/wireless/realtek/rtw89/rtw8852a_rfk_table.c

## Purpose

`rtw8852a_rfk_table.c` is the data body for RTL8852A RF calibration and TSSI programming tables in the `rtw89` driver. It contains ordered register-operation sequences that are consumed elsewhere through exported `struct rtw89_rfk_tbl` objects.

The file is declarative rather than algorithmic. Its job is to encode chip-specific RFK recipes for TSSI system setup, TX power control, DCK/DACK, ADDC/DADC checks, DPK AFE switching, loopback RXIQK preparation, PAS reads, and IQK set/restore states. The companion header exposes the generated table symbols.

## Important APIs and Data Structures

The core data structure is `static const struct rtw89_reg5_def <name>[]`. Each array is a linear RFK script made of macro-created entries:

- `RTW89_DECL_RFK_WM(addr, mask, value)` writes a masked field.
- `RTW89_DECL_RFK_WS(addr, mask)` sets bits.
- `RTW89_DECL_RFK_WC(addr, mask)` clears bits.
- `RTW89_DECL_RFK_WRF(path, addr, mask, value)` writes RF register fields for path-specific operations.
- `RTW89_DECL_RFK_DELAY(ms)` inserts required waits inside calibration sequences.
- `RTW89_DECLARE_RFK_TBL(name)` publishes each private array as a `name_tbl` object matching the extern declarations in the header.

The table families are organized by calibration domain:

- TSSI common/system tables: `rtw8852a_tssi_sys_defs`, `_2g`, and `_5g`.
- TSSI TX power control and HE TB controls: `rtw8852a_tssi_txpwr_ctrl_bb_defs_a`, `_b`, `_2g`, `_5g`, and `_he_tb_defs_a/b`.
- TSSI DCK, DAC gain, slope, RF gap, tracking, moving-average, PAK, enable, disable, and tracking tables.
- RFK AFE and DACK/ADDCK/DADC/DACK tables for RF paths A and B.
- DPK BB/AFE setup and restore tables for path A, path B, and AB combined states.
- DPK loopback RXIQK and PAS read tables.
- IQK set/restore tables for non-DBCC path01 and DBCC path0/path1 modes.

The file declares 74 RFK table objects. Most entries are masked writes, with additional clear/set operations, delay entries, and a small number of RF-register writes used around DADC checks.

## Control Flow

There are no functions or branches in this file. Runtime control flow is encoded by the order of entries in each array:

1. A caller selects the appropriate exported `rtw8852a_*_tbl` symbol for the calibration step, RF path, band, or DBCC mode it is executing.
2. The generic RFK table executor walks the table in array order.
3. Each `rtw89_reg5_def` entry performs its requested masked write, bit set, bit clear, RF register write, or delay.
4. Sequences that need staged hardware transitions are split into named tables such as reset, trigger, restore, set, and readback/preparation phases.

Path separation is visible in address ranges and names. Path A tables mostly use `0x12xx`, `0x58xx`, `0x5exx`, and related addresses, while path B tables mirror them through `0x32xx`, `0x78xx`, `0x7exx`, and related addresses. Combined AB tables program both sides in one sequence.

Band-specific TSSI deltas are also separate. The 2 GHz and 5 GHz TSSI system/control tables update a small subset of common registers with different values, leaving the larger common system and per-path setup tables reusable.

## Dependencies

The file directly includes only `rtw8852a_rfk_table.h`, which in turn includes the RFK table type and macro definitions through `phy.h`.

Important compile-time dependencies are:

- `struct rtw89_reg5_def`, the entry type for the static arrays.
- `struct rtw89_rfk_tbl`, the exported wrapper type declared by `RTW89_DECLARE_RFK_TBL()`.
- RFK declaration macros for masked writes, set/clear operations, RF writes, delays, and table publication.
- The companion header's extern declarations, which must stay synchronized with every `RTW89_DECLARE_RFK_TBL()` in this file.

The file has no Linux API calls, no dynamic allocation, no locks, and no direct hardware access by itself.

## Integration Points

The primary integration point is the RFK/TSSI implementation code that includes the header and chooses these `rtw8852a_*_tbl` objects during RTL8852A calibration. The exact callers are outside this work item, but the names identify the intended use: TSSI setup, DACK/ADDCK/DADC, DPK, IQK, band-specific adjustment, path-specific programming, DBCC/non-DBCC state, and enable/disable/tracking transitions.

The companion header is the public symbol contract. This C file owns the data definitions and uses `RTW89_DECLARE_RFK_TBL()` to create the external `*_tbl` objects referenced by that header.

Integration is also implicit with hardware register layout. Register addresses, masks, and values are chip-specific constants; the RFK executor must preserve table order and mask semantics exactly for the sequences to produce the intended RF state.

## Risks

The highest risk is silent hardware misprogramming. The tables are literal register recipes; an incorrect address, mask, value, order, or delay can compile cleanly but break calibration, TX power behavior, receive quality, or RF path state.

Path mirroring is repetitive and easy to skew. Many path B tables are near mirrors of path A with address ranges shifted from A-side blocks to B-side blocks. A one-entry mismatch can affect only one RF path and may show up as asymmetric performance.

Band and mode deltas are small but important. The 2 GHz, 5 GHz, DBCC, non-DBCC, A-only, B-only, and AB tables intentionally differ in limited fields. Accidental deduplication or broad refactoring would be risky without hardware validation.

The macro layer hides structure fields. Build failures will catch missing macros or type changes, but they will not prove that the encoded operation type, delay length, or register mask has the intended effect.

Because this file exports data used by other modules, removing or renaming a `RTW89_DECLARE_RFK_TBL()` entry without matching header and caller updates will produce link or compile failures.

## Test and Build Signals

Build signals:

- Compiling the `rtw89` driver should catch missing RFK macros, missing `struct rtw89_reg5_def` or `struct rtw89_rfk_tbl` definitions, malformed initializer entries, and mismatches between header declarations and generated table symbols.
- Link or modpost failures would indicate that a declared table symbol is missing or that a generated table object is referenced inconsistently.

Runtime signals:

- RFK/TSSI logs should show expected table execution without timeouts around DACK, ADDCK, DADC, DPK, and IQK phases.
- 2.4 GHz and 5 GHz association/throughput tests should check TX power stability, thermal/TSSI tracking, and path A/B symmetry.
- DBCC and non-DBCC operation should exercise the separate IQK set/restore tables.
- Hardware validation should include repeated enable/disable/tracking transitions and suspend/resume or channel-change paths that reload calibration state.

No tests were run for this report; the work was limited to source inspection of `sources/linux/drivers/net/wireless/realtek/rtw89/rtw8852a_rfk_table.c`.
