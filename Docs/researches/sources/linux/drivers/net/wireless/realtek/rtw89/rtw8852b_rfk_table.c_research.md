# Research: sources/linux/drivers/net/wireless/realtek/rtw89/rtw8852b_rfk_table.c

## Purpose

`rtw8852b_rfk_table.c` defines the Realtek RTL8852B RF calibration table data exported to the rest of the `rtw89` driver. It is a data-only implementation unit: every substantive definition is a `static const struct rtw89_reg5_def` array followed by `RTW89_DECLARE_RFK_TBL(...)`, which publishes the array as a `const struct rtw89_rfk_tbl` object declared by the companion header.

The file groups hardware register programming sequences for analog front-end initialization, ADDC/DADC checks, DACK stages, DPK setup and restore, KIP setup, and TSSI system/txpower/slope/alignment programming. The table names encode the calibration feature, RF path, band, or sub-stage that should consume each sequence.

## Important APIs and Data Structures

The central data structure used directly in this file is `struct rtw89_reg5_def`. Each static array contains ordered register operations emitted through the RFK declaration macros.

`RTW89_DECL_RFK_WM(addr, mask, value)` is the dominant entry form. From usage, it represents a masked write to a memory-mapped or baseband register address. The file uses full-width writes such as `0xffffffff` and narrow bitfield writes such as `BIT(24)`, `0x0f000000`, or `0x3fffffff`.

`RTW89_DECL_RFK_WRF(path, reg, mask, value)` appears only in the DADC enable/disable check tables. It targets RF registers on `RF_PATH_A` or `RF_PATH_B`, specifically RF register `0x8f` bit 13 in this file.

`RTW89_DECL_RFK_DELAY(1)` appears in selected DACK stages and encodes an ordered wait point inside a register sequence.

`RTW89_DECLARE_RFK_TBL(name)` exports each static array as a public RFK table object with the same base name. The header declares these exported objects as `extern const struct rtw89_rfk_tbl`.

The exported table families are:

- AFE init: `rtw8852b_afe_init_defs_tbl`.
- ADDC and DADC checks: `rtw8852b_check_addc_defs_[ab]_tbl`, `rtw8852b_check_dadc_en_defs_[ab]_tbl`, and `rtw8852b_check_dadc_dis_defs_[ab]_tbl`.
- DACK staged sequences: `rtw8852b_dack_s0_[123]_defs_tbl` and `rtw8852b_dack_s1_[123]_defs_tbl`.
- DPK sequences: `rtw8852b_dpk_afe_defs_tbl`, `rtw8852b_dpk_afe_restore_defs_tbl`, and `rtw8852b_dpk_kip_defs_tbl`.
- TSSI system setup: `rtw8852b_tssi_sys_defs_tbl` plus path/band-specific `2g` and `5g` variants for paths A and B.
- TSSI txpower setup: `rtw8852b_tssi_init_txpwr_defs_[ab]_tbl` and HE TB variants.
- TSSI DCK and DAC gain setup: `rtw8852b_tssi_dck_defs_[ab]_tbl` and `rtw8852b_tssi_dac_gain_defs_[ab]_tbl`.
- TSSI slope setup: path/band-specific slope tables and final path-specific slope enable tables.
- TSSI alignment setup: `all` and `part` variants for path A and B across 2 GHz and 5G1/5G2/5G3 groups.

## Control Flow

There are no C functions, branches, loops, callbacks, or dynamic decisions in this file. Runtime control flow is encoded by table order. A consumer that executes an exported `rtw89_rfk_tbl` will process its `rtw89_reg5_def` entries sequentially, applying writes and delays in the order listed.

Several sequences are visibly staged. DACK for path S0 uses `s0_1`, `s0_2`, and `s0_3`; DACK for path S1 mirrors that shape with `s1_1`, `s1_2`, and `s1_3`. The first stage enables DACK-related state, modifies analog and calibration registers, and inserts a delay; the second stage relaxes selected controls and may delay; the third stage disables or restores selected bits.

The path A/path B pattern is consistent. Path A tables usually touch register ranges around `0x12xx`, `0x58xx`, `0x56xx`, and `0x5axx`. Path B tables mirror those with `0x32xx`, `0x78xx`, `0x76xx`, and `0x7axx`. The ADDC path distinction is a single value difference in the `0x20f0` mask `0xc0` field, while DADC path distinction selects path-local registers and RF path constants.

Band-specific TSSI tables encode separate 2 GHz and 5 GHz values. For example, TSSI system tables use `0x33` for 2 GHz path-local fields and `0x44` for 5 GHz, while the `0x0304` field differs between `0x1e` and `0x1d`. TSSI slope and alignment tables further distinguish 2 GHz from 5G1, 5G2, and 5G3 groups.

The DPK AFE and restore tables form an enable/restore pair. The setup table enables DPK-related AFE state across both paths and several shared registers, while the restore table clears many of those bits and reprograms final path-local fields. The KIP table is a very small two-register sequence.

## Dependencies

The only direct include is `"rtw8852b_rfk_table.h"`. All types, macros, register operation encodings, `BIT(...)`, and path constants used by this file arrive through that header's dependency chain.

This file depends on the RFK table declaration macros being able to convert `struct rtw89_reg5_def` arrays into `struct rtw89_rfk_tbl` exports. It also depends on the RFK executor interpreting `RTW89_DECL_RFK_WM`, `RTW89_DECL_RFK_WRF`, and `RTW89_DECL_RFK_DELAY` consistently with the table data.

The data itself depends on RTL8852B hardware register semantics. The file gives raw addresses, masks, and immediate values without symbolic register names or comments, so correctness is tied to external register definitions and vendor calibration requirements not present in this source file.

## Integration Points

The companion header exposes every `RTW89_DECLARE_RFK_TBL(...)` output as an `extern const struct rtw89_rfk_tbl`. Other RTL8852B RF calibration code can select the appropriate exported table by feature, path, band, or stage and pass it to the RFK table executor.

AFE, DACK, DPK, and TSSI calibration flows integrate through separate table families. This keeps high-level calibration code out of the raw register programming details, but it also means call-site ordering matters: for example, a DACK caller must choose the correct staged tables, and a TSSI caller must choose the correct path and band alignment/slope tables.

Path integration is expressed by parallel A/B table names and mirrored address ranges. Band integration is expressed by `2g`, `5g`, `5g1`, `5g2`, and `5g3` suffixes. Partial versus full TSSI alignment is expressed by `part` and `all` suffixes, where `all` tables also initialize shared alignment controls and `part` tables only update the path/band alignment values.

## Risks

The main risk is silent hardware misprogramming. A wrong address, mask, value, table suffix, or table ordering change can compile cleanly while causing calibration failure, transmit power error, sensitivity loss, or path-specific malfunction.

The file contains many near-duplicate A/B and band-specific tables. Mechanical edits can easily update only one path, swap a path-local address range, or carry a path A-only setup into path B. One visible asymmetry is that `rtw8852b_tssi_dac_gain_defs_a` begins with a `0x58b0` `0x00000400` write that has no matching first write in the B table; such asymmetries may be intentional and should not be "normalized" without hardware evidence.

The macros hide the actual generated table names and record formats. If macro definitions change, these static arrays may still compile but export objects with different layout or semantics. Similarly, the use of `BIT(...)` and raw masks assumes correct integer width and mask handling in the macro implementation.

Delays are sparse and stage-specific. Removing or relocating a `RTW89_DECL_RFK_DELAY(1)` entry changes the hardware programming timing even though it does not affect C control flow.

Because the data has no inline comments or symbolic register names, review depends heavily on table naming, address ranges, and comparison against known-good vendor data. That makes generated rewrites and broad formatting edits risky.

## Test and Build Signals

The first build signal is that this translation unit compiles and links with the companion header: every `RTW89_DECLARE_RFK_TBL(...)` output must match a declaration in `rtw8852b_rfk_table.h`, and the macro-generated objects must have valid `struct rtw89_rfk_tbl` type.

A useful static check is a name parity check between this file and the header. Missing declarations break consumers at compile time, while stale declarations can cause link failures when another file references a table that is no longer defined.

Runtime validation needs hardware or driver-level RF calibration coverage. Relevant smoke signals include successful RTL8852B bring-up, AFE initialization, DACK on both paths, DPK setup and restore, TSSI initialization, TSSI DCK/DAC gain programming, 2 GHz and 5 GHz TSSI slope selection, and TSSI alignment for all listed 5 GHz groups.

Path coverage should explicitly exercise both A and B tables, because most table families are duplicated by path with different address ranges. Band coverage should include 2 GHz plus each 5 GHz group used by the alignment tables. Regression symptoms are likely to appear as RF calibration errors, incorrect transmit power, poor receive/transmit performance, or calibration timeout/failure messages from the consuming RFK code.
