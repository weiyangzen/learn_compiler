# Research: sources/linux/drivers/net/wireless/realtek/rtw89/rtw8852c_rfk_table.c

## Purpose

`rtw8852c_rfk_table.c` is a chip-specific RF calibration data table source for the Realtek RTW89 8852C device. It contains no procedural calibration logic of its own; instead, it defines ordered register-operation arrays and exports each array as a `struct rtw89_rfk_tbl` through `RTW89_DECLARE_RFK_TBL()`.

The covered calibrations include DACK/DRCK setup and reload, IQK RX/AFE-BB restore helpers, DPK KIP/MDPD/RX SRAM helpers, and a large TSSI programming set for system setup, 2 GHz/5 GHz path variants, transmit-power control, DCK, BB gain split, slope/alignment defaults, tracking, moving-average offset, and enable/disable sequencing.

## Important APIs and Data Structures

- `static const struct rtw89_reg5_def <name>[]`: the core data structure in this file. Each array is an ordered sequence of RFK parser operations.
- `RTW89_DECLARE_RFK_TBL(<name>)`: emits the exported `const struct rtw89_rfk_tbl <name>_tbl` object for each static definition array.
- `RTW89_DECL_RFK_WM(addr, mask, data)`: creates a masked baseband/MAC register write operation.
- `RTW89_DECL_RFK_WRF(path, addr, mask, data)`: creates an RF register write operation for a path, mostly used for path-specific IQK/TSSI state.
- `RTW89_DECL_RFK_DELAY(ms)`: inserts a parser delay; this file uses it in the DRCK trigger sequence.
- `BIT()`, `MASKDWORD`, `RF_PATH_A`, and `RF_PATH_B`: constants/macros supplied through the included table header and its `phy.h` dependency.

The exported table names are grouped by calibration domain:

- DACK/DRCK: `rtw8852c_dack_reload_defs_tbl`, `rtw8852c_dack_reset_defs_a_tbl`, `rtw8852c_dack_reset_defs_b_tbl`, `rtw8852c_dack_defs_s0_tbl`, `rtw8852c_dack_defs_s1_tbl`, `rtw8852c_drck_defs_tbl`.
- IQK and RX SRAM helpers: `rtw8852c_iqk_rxk_cfg_defs_tbl`, `rtw8852c_iqk_afebb_restore_defs_a_tbl`, `rtw8852c_iqk_afebb_restore_defs_b_tbl`, `rtw8852c_read_rxsram_pre_defs_tbl`, `rtw8852c_read_rxsram_post_defs_tbl`.
- DPK helpers: `rtw8852c_dpk_mdpd_order0_defs_tbl` through `order3`, plus `rtw8852c_dpk_kip_pwr_clk_on_defs_tbl` and `rtw8852c_dpk_kip_pwr_clk_off_defs_tbl`.
- TSSI helpers: system, path, band, DCK, slope, alignment, tracking, moving-average, enable, and disable tables.

## Control Flow

This file has data-declaration flow rather than runtime branches:

1. Include `rtw8852c_rfk_table.h`, gaining `struct rtw89_reg5_def`, `struct rtw89_rfk_tbl`, RF path identifiers, and RFK declaration macros.
2. Define one static `rtw89_reg5_def` array per RFK operation sequence.
3. Immediately publish each array through `RTW89_DECLARE_RFK_TBL(<array_name>)`.
4. Runtime RFK code can pass the generated `<array_name>_tbl` object to the common RFK parser, which walks the entries in source order and applies writes/delays.

The ordering inside each array is significant. Examples include reset toggles that write `0` then `1`, DRCK toggling with a delay, and TSSI enable sequences that program BB registers before RF-path state. There is no local validation or conditional selection; path and band selection is represented by separate exported tables.

## Dependencies

- Direct dependency: `rtw8852c_rfk_table.h`.
- Indirect dependency through the header: `phy.h`, which provides the RFK table types and declaration macros.
- Kernel bit helpers/macros are expected to be available through the included driver headers.
- Build dependency: this translation unit must be compiled with the rest of the RTW89 8852C objects so its exported `_tbl` symbols satisfy users declared by the header.

## Integration Points

The file is integrated as the provider of all `rtw8852c_*_defs_tbl` symbols declared in `rtw8852c_rfk_table.h`. Higher-level 8852C RFK routines select among these tables according to calibration phase, RF path, band, PHY, or channel context, then feed them to the common RFK parser.

Important integration assumptions:

- A-path tables usually target register ranges around `0x12xx`, `0x56xx`, and `0x58xx`, and use `RF_PATH_A` or path `0`.
- B-path tables usually target mirrored ranges around `0x32xx`, `0x76xx`, and `0x78xx`, and use `RF_PATH_B` or path `1`.
- Band-specific TSSI tables encode `2g`, `5g`, and `6g` distinctions in separate arrays rather than runtime conditionals.
- The header and source names must remain exactly synchronized because the source generates `<array>_tbl` symbols while the header exposes those generated names.

## Risks

- Register order risk: many sequences depend on precise write order; reordering can break calibration, especially reset, trigger, restore, and enable/disable flows.
- Mask/value risk: `RTW89_DECL_RFK_WM()` values are mask-relative fields. Incorrect masks or values can silently program unrelated bits or wrong field encodings.
- Path symmetry risk: A/B tables are similar but not identical; mechanical edits can accidentally copy A-path addresses or constants into B-path tables, or vice versa.
- Export mismatch risk: adding/removing/renaming an array requires matching the generated `_tbl` symbol in the header or users will fail to link.
- Hardware-generation risk: these constants appear tightly bound to RTW8852C register layout. Reusing them for another chip or revision without audit would be unsafe.
- Reviewability risk: the file is mostly opaque register data, so semantic errors are hard to catch with normal C review.

## Test and Build Signals

- Compile signal: the file should compile as part of the RTW89 driver object set and produce every `_tbl` symbol declared by `rtw8852c_rfk_table.h`.
- Link signal: users of `rtw8852c_*_defs_tbl` should resolve cleanly; unresolved symbols point to a table/header naming mismatch.
- Parser compatibility signal: every entry must use an RFK declaration macro that creates valid `struct rtw89_reg5_def` data for the common parser.
- Runtime signal: successful RFK init/channel/track flows on RTW8852C hardware are the meaningful behavioral test, because these tables directly program RF/BB hardware state.
- Regression signal: calibration failures, transmit power drift, bad TSSI tracking, IQK/DPK errors, or path-specific failures after table edits should be treated as likely table-data regressions.
