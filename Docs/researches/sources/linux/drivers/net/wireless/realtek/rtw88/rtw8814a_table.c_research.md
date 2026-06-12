# Research: sources/linux/drivers/net/wireless/realtek/rtw88/rtw8814a_table.c

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_0e7eeaa2de6c_0001: lines 1-10250
- chunk_942bdb14664b_0002: lines 10251-20494
- chunk_3cdda5efd62b_0003: lines 20495-23930

## Synthesized Findings

### chunk_0e7eeaa2de6c_0001 lines 1-10250

# Chunk Research: chunk_0e7eeaa2de6c_0001

Source path: `sources/linux/drivers/net/wireless/realtek/rtw88/rtw8814a_table.c`
Line range: 1-10250

## Scope

This chunk is the opening slice of the Realtek rtw88 RTL8814A hardware table source. It starts with the dual GPL/BSD SPDX header, includes `main.h`, `phy.h`, and `rtw8814a_table.h`, and then defines generated-style immutable PHY/MAC/RF programming data.

The visible range contains complete definitions and `struct rtw_table` declarations for:

- `rtw8814a_mac_tbl`, backed by `static const u32 rtw8814a_mac[]`.
- `rtw8814a_agc_tbl`, backed by `static const u32 rtw8814a_agc[]`.
- `rtw8814a_bb_tbl`, backed by `static const u32 rtw8814a_bb[]`.
- BB power-by-rate tables `rtw8814a_bb_pg_tbl`, `rtw8814a_bb_pg_type0_tbl`, `rtw8814a_bb_pg_type2_tbl`, `rtw8814a_bb_pg_type3_tbl`, `rtw8814a_bb_pg_type4_tbl`, `rtw8814a_bb_pg_type5_tbl`, `rtw8814a_bb_pg_type7_tbl`, and `rtw8814a_bb_pg_type8_tbl`.
- `rtw8814a_rf_a_tbl`, backed by the complete RF path A table.

The chunk also begins `static const u32 rtw8814a_rf_b[]` at line 8591, but the requested range ends at line 10250 in the middle of that initializer. The closing initializer and `RTW_DECL_TABLE_RF_RADIO(rtw8814a_rf_b, B)` are outside this chunk.

## APIs And Exported Surface

The exported surface is made from macro-expanded `const struct rtw_table` objects. The backing arrays are `static const` and file-local; consumers use only the exported table symbols declared in `rtw8814a_table.h`.

The `RTW_DECL_TABLE_PHY_COND(name, cfg)` declarations wrap raw `u32` register streams in `struct rtw_table` objects with:

- `.data = name`
- `.size = ARRAY_SIZE(name)`
- `.parse = rtw_parse_tbl_phy_cond`
- `.do_cfg = rtw_phy_cfg_mac`, `rtw_phy_cfg_agc`, or `rtw_phy_cfg_bb`
- `.rf_path = 0` for non-RF tables

The `RTW_DECL_TABLE_RF_RADIO(rtw8814a_rf_a, A)` declaration uses the same conditional parser but sets `.do_cfg = rtw_phy_cfg_rf` and `.rf_path = RF_PATH_A`.

The `RTW_DECL_TABLE_BB_PG(name)` declarations wrap arrays of `struct rtw_phy_pg_cfg_pair`, parsed by `rtw_parse_tbl_bb_pg`. Each entry has `{ band, rf_path, tx_num, addr, bitmask, data }` and feeds power-by-rate storage rather than writing registers directly.

The main RTL8814A chip descriptor in `rtw8814a.c` references the tables from this chunk through `.mac_tbl`, `.agc_tbl`, `.bb_tbl`, `.rf_tbl[0]`, and selected RFE definitions. RFE option 0 uses `rtw8814a_bb_pg_type0_tbl`; RFE option 1 uses the default `rtw8814a_bb_pg_tbl`. Other BB PG type tables are exported in this file/header but are not visibly selected by the two `rtw8814a_rfe_defs[]` entries inspected in `rtw8814a.c`.

## Control Flow

There are no functions or branches written as C control flow in this chunk. Runtime behavior is data-driven:

1. `rtw8814a_mac_init()` calls `rtw_load_table(rtwdev, rtwdev->chip->mac_tbl)`, which dispatches to `rtw_parse_tbl_phy_cond()` and then `rtw_phy_cfg_mac()` for matched entries. MAC entries are written as 8-bit writes.
2. `rtw8814a_phy_set_param()` powers on the BB/RF domains, then loads `bb_tbl` and `agc_tbl`. BB entries use 32-bit writes plus delay pseudo-address handling; AGC entries use 32-bit writes.
3. The same PHY setup path loads RF tables for each enabled RF path. The complete RF path A data in this chunk is parsed with `RF_PATH_A`; the RF path B table begins here but is not complete until the next chunk.
4. BB power-by-rate tables are loaded through RFE-specific paths, parsed by `rtw_parse_tbl_bb_pg()`, and stored into HAL TX power-by-rate state via `rtw_phy_store_tx_power_by_rate()`.

The raw `u32` streams contain Realtek conditional-table opcodes mixed with register/value pairs. Values such as `0x800000..`, `0x900000..`, `0xA0000000`, and `0xB0000000` are interpreted by `rtw_parse_tbl_phy_cond()` as IF/ELIF/ELSE/ENDIF-style condition tiles. Ordinary address/data pairs are applied only when the current condition block matches the device's PHY condition state.

## State And Data Model

This chunk does not allocate mutable state. It defines read-only initialization/calibration data that mutates device state only when loaded by the driver.

The MAC table at lines 9-155 programs byte-addressed MAC registers, including queue/EDCA-like register regions, interrupt/mask-looking blocks, and path-related MAC addresses. It is compact and complete in this chunk.

The AGC table at lines 157-3248 is a large conditional gain table. It repeatedly writes register `0x81c` with packed gain/index values and later writes path-specific baseband addresses such as `0xc50`, `0xe50`, `0x1850`, and `0x1a50`. Its values are selected by condition opcodes before being passed to `rtw_phy_cfg_agc()`.

The BB table at lines 3250-5442 programs baseband registers from the `0x800` range and path-specific ranges around `0xcxx`, `0exx`, `0x18xx`, and `0x1axx`. It includes delay pseudo-address support through the shared BB config callback if the table contains addresses such as `0xfe`, `0xfd`, `0xfc`, `0xfb`, `0xfa`, or `0xf9`.

The BB PG tables at lines 5444-6538 encode per-band, per-RF-path, per-TX-count power-by-rate offsets. The address pattern maps RF paths A-D to baseband register windows including `0x0c20`/`0x0e20`/`0x1820`/`0x1a20` and related offsets. Variants type0/type2/type3/type4/type5/type7/type8 mostly preserve the same shape while changing packed offset data.

The RF path A table at lines 6540-8589 is complete and exported as `rtw8814a_rf_a_tbl`. It configures RF registers such as `0x018`, `0x040`, `0x058`, `0x07f`, `0x0b0`-family entries, `0x034`-`0x036` sequences, and delay pseudo-address `0xffe`. The RF callback writes these through `rtw_write_rf()` using `RFREG_MASK` and inserts small delays.

The RF path B table begins at line 8591 and is structurally similar to RF path A, but this chunk ends while still listing repeated writes to RF register `0x036`. It is not a valid standalone C initializer within this chunk boundary.

## Dependencies

- `main.h` provides `struct rtw_table`, `rtw_load_table()`, RF path enums, `RFREG_MASK`, and broad driver types used by the parser/callback signatures.
- `phy.h` provides `struct rtw_phy_pg_cfg_pair`, the table declaration macros, parser prototypes, and config callback prototypes.
- `rtw8814a_table.h` declares the exported table symbols created by this source file.
- `phy.c` implements `rtw_parse_tbl_phy_cond()`, `rtw_parse_tbl_bb_pg()`, `rtw_phy_cfg_mac()`, `rtw_phy_cfg_agc()`, `rtw_phy_cfg_bb()`, and `rtw_phy_cfg_rf()`.
- `rtw8814a.c` wires the exported table objects into `rtw8814a_hw_spec`, loads MAC/BB/AGC/RF tables during init, and chooses RFE-specific BB PG tables.

## Risks And Review Notes

- This is hardware programming data; manual numeric edits are high risk. A single wrong address, mask-like literal, condition opcode, or RF path value can alter MAC/BB/RF initialization without producing a compiler warning.
- The conditional parser assumes the `u32` PHY/RF arrays are a sequence of two-word tiles. Odd element counts, dropped condition terminators, or misaligned insertions would corrupt all following parse interpretation.
- MAC tables use `rtw_write8()`, while AGC/BB use `rtw_write32()` and RF uses `rtw_write_rf()`. Moving an entry between table classes or using the wrong declaration macro would change access width and bus target.
- Delay sentinels are table-type-specific: BB handles `0xfe`/`0xfd`/`0xfc`/`0xfb`/`0xfa`/`0xf9`, while RF handles `0xffe` and `0xfe`. Treating these as normal register addresses would produce incorrect hardware access.
- BB PG entries are not immediate register writes; they populate TX power-by-rate state. Confusing them with BB register configuration would miss their dependency on band, RF path, TX stream count, and bitmask fields.
- The requested chunk ends mid-`rtw8814a_rf_b[]`. Any per-file merge must join this chunk with the next one before drawing conclusions about RF path B completeness or table declaration consistency.

## Unresolved Cross-Chunk References

- The remainder of `rtw8814a_rf_b[]`, its closing brace, and `RTW_DECL_TABLE_RF_RADIO(rtw8814a_rf_b, B)` are after line 10250.
- RF path C and D tables, TX power limit tables, power tracking tables, and power sequence arrays are later in the same source file and are outside this chunk.
- `rtw8814a_table.h` declares many symbols that are not defined in this chunk, including `rtw8814a_rf_c_tbl`, `rtw8814a_rf_d_tbl`, TX power limit tables, power tracking tables, and card enable/disable flows.
- The exact semantic meaning of most numeric register values depends on RTL8814A hardware documentation and the Realtek table generator, neither of which is visible in this source chunk.


### chunk_942bdb14664b_0002 lines 10251-20494

# Chunk Research: chunk_942bdb14664b_0002

Source: `sources/linux/drivers/net/wireless/realtek/rtw88/rtw8814a_table.c`  
Line range: 10251-20494

## Scope

This chunk is a middle slice of the oversized RTL8814A table source. It starts inside the already-open `rtw8814a_rf_b[]` RF radio table, completes RF path B, contains all of `rtw8814a_rf_c[]` and `rtw8814a_rf_d[]`, then enters the TX power limit data region. The chunk includes complete TX power limit arrays for the default table and types 0, 1, 2, 3, and 5, and ends inside the opening section of `rtw8814a_txpwr_lmt_type7[]`.

## APIs And Exported Tables

- `RTW_DECL_TABLE_RF_RADIO(rtw8814a_rf_b, B)` at line 10548 exports the path-B RF table completed by this chunk as `rtw8814a_rf_b_tbl`.
- `RTW_DECL_TABLE_RF_RADIO(rtw8814a_rf_c, C)` at line 12551 exports the full path-C RF table defined at lines 10550-12549 as `rtw8814a_rf_c_tbl`.
- `RTW_DECL_TABLE_RF_RADIO(rtw8814a_rf_d, D)` at line 14583 exports the full path-D RF table defined at lines 12553-14581 as `rtw8814a_rf_d_tbl`.
- `RTW_DECL_TABLE_TXPWR_LMT(...)` exports typed power-limit tables for `rtw8814a_txpwr_lmt`, `rtw8814a_txpwr_lmt_type0`, `type1`, `type2`, `type3`, and `type5` at lines 15560, 16537, 17514, 18491, 19468, and 20445.
- `rtw8814a_txpwr_lmt_type7[]` begins at line 20447, but its declaration and `RTW_DECL_TABLE_TXPWR_LMT(rtw8814a_txpwr_lmt_type7)` are outside this chunk.

The RF macros expand through `RTW_DECL_TABLE_PHY_COND_CORE` to `const struct rtw_table` instances with `.parse = rtw_parse_tbl_phy_cond`, `.do_cfg = rtw_phy_cfg_rf`, and `.rf_path = RF_PATH_B/C/D`. The TX power limit macro creates `struct rtw_table` instances with `.parse = rtw_parse_tbl_txpwr_lmt`.

## Control Flow

RF table data is not executable code, but the `u32` streams drive `rtw_parse_tbl_phy_cond()`. Each two-word tile is interpreted either as a conditional marker or as an `{ addr, data }` RF write. Conditional markers such as `0x80000001`, `0x90000002`, `0xA0000000`, and `0xB0000000` encode `if`/`elif`/`else`/`endif` style branch control through `struct rtw_phy_cond`. When a branch matches the current hardware condition, `rtw_phy_cfg_rf()` writes `data` to RF register `addr` on the table's fixed RF path with `rtw_write_rf(..., RFREG_MASK, data)` and delays briefly.

Within this range, the RF tables repeatedly bracket register sequences by RFE/package/interface conditions. Visible programming patterns include path-local writes to RF registers `0x018`, `0x03A`-`0x03C`, `0x034`-`0x038`, `0x051`-`0x066`, `0x081`-`0x08D`, `0x0DF`, and `0x0EF`. The chunk starts in the tail of an RF-B conditional block programming register `0x036`, then continues through RF-B final calibration/control writes, RF-C setup, RF-D setup, and their table exports.

TX power limit tables are parsed by `rtw_parse_tbl_txpwr_lmt()`. For each `struct rtw_txpwr_lmt_cfg_pair`, the parser records the configured regulatory domain bit and calls `rtw_phy_set_tx_power_limit(rtwdev, regd, band, bw, rs, ch, txpwr_lmt)`. After the table is consumed, missing regulatory domains are filled from an alternative domain or world-wide defaults, and `rtw_xref_txpwr_lmt()` cross-fills related 5 GHz rate-section limits.

## State And Data Shape

The RF portion stores immutable `static const u32` arrays. The parser treats them as packed pairs, so the count and ordering of 32-bit words are part of the ABI between generated table data and `rtw_parse_tbl_phy_cond()`. The path is not embedded in each data row; it comes from the exported `rtw_table.rf_path`.

The TX power limit portion stores immutable arrays of:

```c
struct rtw_txpwr_lmt_cfg_pair {
	u8 regd;
	u8 band;
	u8 bw;
	u8 rs;
	u8 ch;
	s8 txpwr_lmt;
};
```

The complete TX power limit tables visible in this chunk each have 972 entries: default, type0, type1, type2, type3, and type5. The first 47 entries of `type7` are visible before the line-range cutoff. Values use `63` as a frequent high/sentinel-like limit in 5 GHz upper channel rows; interpretation is outside this table file and belongs to the PHY power-limit code.

The chunk mutates no runtime state directly. Runtime state is changed only when exported tables are loaded: RF registers are written by `rtw_phy_cfg_rf()`, and HAL TX power limit matrices are populated by `rtw_parse_tbl_txpwr_lmt()`.

## Dependencies

- Local includes at the file top, outside this chunk: `main.h`, `phy.h`, and `rtw8814a_table.h`.
- Table declaration and parsing types: `struct rtw_table` in `main.h`, `struct rtw_txpwr_lmt_cfg_pair` and `RTW_DECL_TABLE_*` macros in `phy.h`.
- RF execution path: `rtw_parse_tbl_phy_cond()`, `check_positive()`, `rtw_phy_cfg_rf()`, `rtw_write_rf()`, `RFREG_MASK`, and `enum rtw_rf_path`.
- TX power limit execution path: `rtw_parse_tbl_txpwr_lmt()`, `rtw_phy_set_tx_power_limit()`, `rtw_regd_has_alt()`, `rtw_cfg_txpwr_lmt_by_alt()`, and `rtw_xref_txpwr_lmt()`.
- Board/RFE selection: `rtw_chip_board_info_setup()` loads `rfe_def->txpwr_lmt_tbl`; for RTL8814A, visible `rtw8814a_rfe_defs` outside this chunk select at least `rtw8814a_txpwr_lmt_type0_tbl` for RFE 0 and `rtw8814a_txpwr_lmt_type1_tbl` for RFE 1. Other tables in this chunk may be externally declared but not selected by the visible `rtw8814a.c` RFE map.

## Risks

- The line range starts inside `rtw8814a_rf_b[]`; interpreting only this chunk without the previous lines loses the opening declaration and earlier conditional context for RF-B.
- The line range ends inside `rtw8814a_txpwr_lmt_type7[]`; the `type7` table is incomplete here and must not be treated as a valid standalone table from this chunk alone.
- RF conditional markers are encoded as ordinary-looking `u32` values. Any insertion, deletion, odd word count, or branch marker corruption can desynchronize `rtw_parse_tbl_phy_cond()` and cause writes to the wrong RF registers or wrong hardware variants.
- RF-C and RF-D are mostly parallel to RF-B but not byte-identical; for example RF-D has distinct `0x03B` values around its early gain-programming blocks. Bulk deduplication or mechanical edits across paths would risk changing path-specific calibration.
- TX power limit entries rely on compact numeric enums for regulatory domain, band, bandwidth, rate section, and channel index. The table has no named initializers, so enum drift or mistaken column order would silently misconfigure regulatory limits.
- Several exported TX power limit tables in this chunk may not be referenced by the visible RTL8814A RFE definition table. Dead-looking tables should not be removed without checking other build configurations, external declarations, or downstream references.

## Unresolved Cross-Chunk References

- `rtw8814a_rf_b[]` begins before line 10251. The complete RF-B setup, including array declaration and early register programming, is in the previous chunk.
- `rtw8814a_txpwr_lmt_type7[]` continues after line 20494 and is exported later. The rest of type7 and subsequent type8/power-tracking tables are in the next chunk.
- The file header, earlier MAC/AGC/BB/BB-PG/RF-A tables, and all `extern` declarations in `rtw8814a_table.h` are outside this chunk.
- The precise numeric meanings of `regd`, `band`, `bw`, `rs`, and `ch` depend on enums and parser logic outside this chunk, especially regulatory and PHY code.
- Runtime selection of `rtw8814a_rf_*_tbl` and the full RFE table wiring live outside this source slice in chip setup code.


### chunk_3cdda5efd62b_0003 lines 20495-23930

# Chunk Research: chunk_3cdda5efd62b_0003

Source path: `sources/linux/drivers/net/wireless/realtek/rtw88/rtw8814a_table.c`
Line range: 20495-23930

## Scope

This chunk is the tail of the 8814A table source. It begins in the middle of the `rtw8814a_txpwr_lmt_type7[]` TX power limit table, completes that table, defines the full `rtw8814a_txpwr_lmt_type8[]` table, defines six TX power tracking table sets, and ends with 8814A power-sequence command arrays plus the exported card enable/disable flow lists.

The code is almost entirely static or exported constant data. There are no functions or branches defined directly in this range, but the data controls regulatory TX power limits, thermal power tracking swing-table selection, and hardware power-on/power-off sequencing.

## APIs And Data Defined

- `RTW_DECL_TABLE_TXPWR_LMT(rtw8814a_txpwr_lmt_type7)` at line 21422 exports `rtw8814a_txpwr_lmt_type7_tbl` as a `struct rtw_table` with `.parse = rtw_parse_tbl_txpwr_lmt`.
- `static const struct rtw_txpwr_lmt_cfg_pair rtw8814a_txpwr_lmt_type8[]` spans lines 21424-22397 and is exported through `RTW_DECL_TABLE_TXPWR_LMT(rtw8814a_txpwr_lmt_type8)` at line 22399.
- Each TX power limit row has the shape `{ regd, band, bw, rs, ch, txpwr_lmt }`, matching `struct rtw_txpwr_lmt_cfg_pair` in `phy.h`. Values are later parsed into `hal->tx_pwr_limit_2g` or `hal->tx_pwr_limit_5g`.
- The visible tail of `rtw8814a_txpwr_lmt_type7[]` covers numerous 2.4 GHz and 5 GHz regulatory/bandwidth/rate-section/channel combinations. The chunk does not include that table's declaration or first rows.
- `rtw8814a_txpwr_lmt_type8[]` is a complete table in this chunk. It heavily uses `46` as the configured limit, with `63` appearing at many upper-channel or CCK/edge entries. Since the chip's `max_power_index` is `0x3f`, `63` behaves as the unclamped maximum/index value in the generic parser.
- Default power tracking tables are defined at lines 22401-22603: 5 GHz path groups D/C/B/A, positive and negative variants, plus 2.4 GHz OFDM and CCK path arrays for RF paths A-D.
- Type-specific power tracking table sets are defined for type0, type2, type5, type7, and type8 at lines 22604-23575. Each set has the same shape: 5 GHz 3-row arrays per path and direction, 2.4 GHz OFDM arrays per path and direction, and 2.4 GHz CCK arrays per path and direction.
- Exported `struct rtw_pwr_track_tbl` objects are defined at lines 22561, 22764, 22967, 23170, 23373, and 23576. These objects wire the path/rate/channel arrays into named fields such as `.pwrtrk_5ga_p`, `.pwrtrk_2gb_n`, and `.pwrtrk_2g_cckd_p`.
- Power-sequence command arrays are defined at lines 23619-23917:
  - `init_power_on_8814a[]`
  - `trans_carddis_to_cardemu_8814a[]`
  - `trans_cardemu_to_act_8814a[]`
  - `trans_act_to_cardemu_8814a[]`
  - `trans_cardemu_to_carddis_8814a[]`
- The exported flow lists at lines 23919-23930 are:
  - `card_enable_flow_8814a[] = { init_power_on_8814a, trans_carddis_to_cardemu_8814a, trans_cardemu_to_act_8814a, NULL }`
  - `card_disable_flow_8814a[] = { trans_act_to_cardemu_8814a, trans_cardemu_to_carddis_8814a, NULL }`

## Control Flow

There is no direct executable control flow in this chunk. Runtime control is data-driven through generic rtw88 helpers:

1. TX power limit tables are wrapped by `RTW_DECL_TABLE_TXPWR_LMT`, which creates `struct rtw_table` descriptors.
2. The selected RFE definition supplies one such table as `.txpwr_lmt_tbl`.
3. `rtw_load_table()` calls the table parser, `rtw_parse_tbl_txpwr_lmt()`.
4. The parser iterates every `rtw_txpwr_lmt_cfg_pair`, maps channels to internal 2G/5G indices, clamps the signed limit to the chip max power index, fills the corresponding HAL limit array, fills missing regulatory domains from alternatives or WW, and cross-references 5 GHz HT/VHT rate-section limits where one side remains at max.

Thermal power tracking is also data-driven:

1. The selected RFE definition supplies a `struct rtw_pwr_track_tbl`.
2. `rtw_phy_config_swing_table()` chooses 2.4 GHz CCK tables when `tx_rate <= DESC_RATE11M`, 2.4 GHz OFDM tables for higher 2.4 GHz rates, and one of three 5 GHz table rows for 5 GHz channel groups.
3. The function maps RF path A/B/C/D to the corresponding A/B/C/D table pointers in the exported object.

Power sequencing is interpreted by `rtw_pwr_seq_parser()` through the chip's `.pwr_on_seq` and `.pwr_off_seq` pointers:

1. Enable flow starts with a USB-only initialization write to `0x10c2`, moves from card-disabled to card-emulation state, then from card-emulation to active state.
2. Disable flow moves from active to card-emulation state, then card-emulation to card-disabled state.
3. Each sequence is an ordered list of `WRITE`, `POLLING`, `DELAY`, and final `END` commands. The final exported flow arrays are NULL-terminated.

## State And Data Effects

- TX power limit rows affect `struct rtw_hal` TX power limit state after parsing. For 2.4 GHz channels, limits are written to `hal->tx_pwr_limit_2g[regd][bw][rs][ch_idx]`; for 5 GHz, they are written to `hal->tx_pwr_limit_5g[regd][bw][rs][ch_idx]`.
- The parser also updates the WW regulatory domain entry to the minimum of the existing WW value and each parsed value. This makes every row able to narrow worldwide fallback limits.
- Power tracking arrays are immutable lookup data. Consumers store pointers to these arrays in `struct rtw_swing_table`; later thermal tracking logic uses the selected positive/negative arrays to choose TX swing compensation values.
- Power-sequence arrays mutate hardware state through MMIO writes/polls/delays when interpreted. Most commands target `RTW_PWR_ADDR_MAC`; some are gated to USB or PCI via `RTW_PWR_INTF_USB_MSK` and `RTW_PWR_INTF_PCI_MSK`.
- Important register effects visible in the power sequences include writes to low MAC/system control addresses such as `0x0005`, `0x0006`, `0x0007`, `0x0008`, `0x0012`, `0x0015`, `0x0023`, `0x0041`, `0x0042`, `0x0046`, `0x004e`, `0x0062`, `0x0066`, `0x0070`, `0x0071`, `0x0080`, `0x0081`, `0x0091`, `0x00f0`, `0x0301`, `0x0c00`, `0x0e00`, `0x1002`, and `0x10c2`.

## Dependencies

- `rtw8814a_table.h` declares the exported symbols from this chunk: TX power limit table descriptors, power tracking tables, and card power flow arrays.
- `phy.h` defines `struct rtw_txpwr_lmt_cfg_pair` and `RTW_DECL_TABLE_TXPWR_LMT`.
- `main.h` defines `struct rtw_pwr_track_tbl`, `RTW_PWR_TRK_TBL_SZ`, `RTW_PWR_TRK_5G_NUM`, `RTW_PWR_TRK_5G_1/2/3`, `struct rtw_pwr_seq_cmd`, power command opcodes, interface masks, cut masks, and address base constants.
- `rtw8814a.c` uses `rtw8814a_txpwr_lmt_type0_tbl`, `rtw8814a_txpwr_lmt_type1_tbl`, `rtw8814a_rtw_pwrtrk_type0_tbl`, and `rtw8814a_rtw_pwrtrk_tbl` in the visible RFE definitions, and uses `card_enable_flow_8814a`/`card_disable_flow_8814a` in `rtw8814a_hw_spec`.
- The type2/type5/type7/type8 TX power limit and power tracking exports are declared in the table header, but no in-range consumer was visible in the checked `rtw8814a.c` RFE table. They may be intended for additional RFE definitions, downstream variants, or future cross-file use.
- `phy.c` supplies `rtw_parse_tbl_txpwr_lmt()` and `rtw_phy_config_swing_table()`, which give semantics to the TX power limit rows and power tracking tables.
- `mac.c` and `rtw88xxa.c` call `rtw_pwr_seq_parser()` on the chip power sequence pointers during power transitions.
- Channel indexing for TX power limits depends on `rtw_channel_idx_5g[]` in `phy.c`; 2.4 GHz channels are converted as `channel - 1`.

## Risks And Invariants

- The requested range starts at line 20495 inside `rtw8814a_txpwr_lmt_type7[]`. Any analysis of type7 coverage is incomplete without the preceding chunk that contains the declaration and early rows.
- TX power limit rows must keep all six fields in the correct order. A swapped `band`, `bw`, `rs`, or `ch` value can still compile but program the wrong HAL power-limit slot.
- Values using `63` are significant because the 8814A chip max power index is `0x3f`; changing them can turn an effectively maximum/no-limiting entry into a real cap, or vice versa.
- 5 GHz channel numbers must be present in `rtw_channel_idx_5g[]`; otherwise `rtw_phy_set_tx_power_limit()` warns and skips the row. The visible channel set includes standard 5 GHz channels such as 36-64, 100-140, and 149-165, plus narrower entries such as 38, 42, 46, 54, 58, 62, 102, 106, 110, 118, 122, 126, 134, 151, 155, and 159.
- The power tracking table dimensions are fixed by `RTW_PWR_TRK_5G_NUM == 3` and `RTW_PWR_TRK_TBL_SZ == 30`. Each initializer must retain exactly the expected number of rows and entries, or compilation should fail or warn depending on initializer shape.
- The mapping of table names to RF paths is inverted relative to alphabetical order in the 5 GHz selection code: `pwrtrk_5ga_*` is assigned to RF path A, `5gb` to B, `5gc` to C, and `5gd` to D. The struct initializers must preserve that semantic mapping.
- Power-sequence ordering is a hardware contract. Reordering writes, polling before enabling a bit, dropping `END`, or removing the NULL flow terminator could break power-on/off or cause parser overrun.
- Interface masks are part of correctness. USB-only and PCI-only commands in `init_power_on_8814a`, `trans_carddis_to_cardemu_8814a`, and `trans_act_to_cardemu_8814a` must not be blindly applied to all transports.
- Polling commands can fail or time out in the parser if preceding writes or hardware state assumptions are wrong. The most visible polling points are `0x0006` bit 1 during card-emulation-to-active, `0x0005` bit 0 during active entry, and `0x0005` bit 1 during active-to-card-emulation.

## Unresolved Cross-Chunk References

- The declaration and first part of `rtw8814a_txpwr_lmt_type7[]` are before line 20495, so the full type7 regulatory/channel coverage cannot be verified from this chunk alone.
- Earlier TX power limit tables for default/type0/type1/type2/type3/type5 and BB power group tables are outside this chunk; comparing their RFE-specific differences requires earlier chunks.
- The exact reason the table file exports type2/type5/type7/type8 power tracking and TX power limit variants is unresolved in this chunk. The visible `rtw8814a.c` RFE definitions only select type0 and default/type1-style tables.
- Hardware register semantics for the raw power-sequence offsets are not defined here. Their names and bit meanings must be resolved from Realtek register definitions or adjacent driver code.
- The parser implementation for `rtw_pwr_seq_parser()` is outside this chunk, so timeout behavior, mask/value matching semantics, and interface/cut filtering details are external.
- The final line range ends at the end of `card_disable_flow_8814a[]`; any subsequent file-level metadata or exports are outside the requested chunk, though the source appears to end at this flow list.

