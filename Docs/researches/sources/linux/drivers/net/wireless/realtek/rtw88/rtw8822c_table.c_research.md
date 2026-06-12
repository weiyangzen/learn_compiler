# Research: sources/linux/drivers/net/wireless/realtek/rtw88/rtw8822c_table.c

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_9a3140185bd2_0001: lines 1-11730
- chunk_e2879a7fe39f_0002: lines 11731-21779
- chunk_83edb7a434ae_0003: lines 21780-33745
- chunk_8c7e3250ceb6_0004: lines 33746-43415
- chunk_004cfba5ba10_0005: lines 43416-46105

## Synthesized Findings

### chunk_9a3140185bd2_0001 lines 1-11730

# Chunk Research: chunk_9a3140185bd2_0001

Source path: `sources/linux/drivers/net/wireless/realtek/rtw88/rtw8822c_table.c`
Line range: 1-11730

## Scope

This chunk is the opening portion of the Realtek RTW8822C PHY/RF table source. It is almost entirely static configuration data, not executable algorithm code. The covered range contains:

- file headers and dependencies at lines 1-8;
- a complete empty `rtw8822c_mac[]` table and its table descriptor declaration at lines 10-13;
- a complete `rtw8822c_agc[]` AGC table and descriptor declaration at lines 15-1858;
- a complete `rtw8822c_bb[]` baseband table and descriptor declaration at lines 1860-3303;
- a complete `rtw8822c_bb_pg_type0[]` power-by-rate table and descriptor declaration at lines 3305-3354;
- the beginning of `rtw8822c_rf_a[]` at line 3356, continuing past line 11730 and therefore not complete in this chunk.

## APIs And Symbols

The chunk defines static backing arrays and uses declaration macros to publish selected arrays as `const struct rtw_table` objects:

- `rtw8822c_mac[]` is empty. `RTW_DECL_TABLE_PHY_COND(rtw8822c_mac, rtw_phy_cfg_mac)` emits `rtw8822c_mac_tbl` with `.parse = rtw_parse_tbl_phy_cond` and `.do_cfg = rtw_phy_cfg_mac`.
- `rtw8822c_agc[]` is a `u32` pair stream. `RTW_DECL_TABLE_PHY_COND(rtw8822c_agc, rtw_phy_cfg_agc)` emits `rtw8822c_agc_tbl` with the conditional PHY-table parser and AGC register write callback.
- `rtw8822c_bb[]` is a `u32` pair stream. `RTW_DECL_TABLE_PHY_COND(rtw8822c_bb, rtw_phy_cfg_bb)` emits `rtw8822c_bb_tbl` with the conditional PHY-table parser and BB register write/delay callback.
- `rtw8822c_bb_pg_type0[]` is an array of `struct rtw_phy_pg_cfg_pair`. `RTW_DECL_TABLE_BB_PG(rtw8822c_bb_pg_type0)` emits `rtw8822c_bb_pg_type0_tbl` with `.parse = rtw_parse_tbl_bb_pg`.
- `rtw8822c_rf_a[]` starts here as a static `u32` RF register table, but this chunk does not include its closing brace or `RTW_DECL_TABLE_RF_RADIO(rtw8822c_rf_a, A)`. The public `rtw8822c_rf_a_tbl` descriptor is therefore a cross-chunk symbol, not fully visible here.

The declarations rely on `struct rtw_table` from `main.h` and table macros from `phy.h`. Public extern declarations for the emitted table descriptors are in `rtw8822c_table.h`.

## Control Flow

This file does not call functions directly. Runtime control flow is indirect and table-driven:

- `rtw8822c_hw_spec` in `rtw8822c.c` points `.mac_tbl`, `.agc_tbl`, `.bb_tbl`, `.rfk_init_tbl`, and `.rf_tbl[]` at table descriptors from this file.
- `rtw_phy_load_tables()` loads the chip tables through `rtw_load_table()`, which dispatches to `tbl->parse`.
- For `rtw8822c_mac_tbl`, `rtw8822c_agc_tbl`, and `rtw8822c_bb_tbl`, `rtw_parse_tbl_phy_cond()` scans the `u32` stream as address/data pairs or conditional control tiles. Matched data pairs are passed to the descriptor's `.do_cfg` callback.
- For `rtw8822c_bb_pg_type0_tbl`, `rtw_parse_tbl_bb_pg()` iterates fixed `struct rtw_phy_pg_cfg_pair` entries and stores decoded per-rate power offsets into HAL state.
- The visible RF-A entries will later be consumed through the same conditional PHY parser once the out-of-chunk `rtw8822c_rf_a_tbl` descriptor is reached. That descriptor should set `.do_cfg = rtw_phy_cfg_rf` and `.rf_path = RF_PATH_A`.

The `u32` tables contain explicit conditional markers such as `0x83000000`, `0x90000015`, `0x93000015`, `0xA0000000`, and `0xB0000000`. These are interpreted by `rtw_parse_tbl_phy_cond()` as branch and condition records, not as ordinary register addresses. Visible conditional regions select different AGC/BB/RF writes for package, cut, interface, or RFE conditions represented in `hal->phy_cond`.

## State Effects

The MAC table has no state effect because it is empty.

The AGC table primarily targets baseband/AGC register addresses around `0x1D70` and `0x1D90`, repeatedly programming long indexed sequences under several condition blocks. At runtime `rtw_phy_cfg_agc()` writes each matched pair with `rtw_write32(rtwdev, addr, data)`.

The BB table writes many baseband registers across ranges including `0x800`-`0xDF8`, `0x1800`-`0x1EF8`, `0x3A00`-`0x3AA4`, and `0x4000`-`0x41FC`. It includes repeated writes to the same register to stream indexed data, for example `0x1E84`, `0x1830`, `0x4130`, and `0x1D94`. `rtw_phy_cfg_bb()` also treats special pseudo-addresses `0xfe`, `0xfd`, `0xfc`, `0xfb`, `0xfa`, and `0xf9` as sleep/delay commands, though this chunk's prominent BB entries are normal register/data pairs.

The BB power-group table stores 47 visible per-band/per-path/per-stream power-by-rate records. Entries use full masks (`0xffffffff`) and addresses such as `0x0c20`-`0x0c4c` for RF path 0 and `0x0e20`-`0x0e4c` for RF path 1. The parser maps those addresses to OFDM/HT/VHT rate groups and writes offsets into `hal->tx_pwr_by_rate_offset_2g` or `hal->tx_pwr_by_rate_offset_5g`.

The RF-A prefix starts by setting RF registers such as `0x000`, `0x018`, `0x093`, `0x0DE`, then enters many condition blocks for RF registers including `0x08E`, `0x085`, `0x0EE`, `0x033`, `0x03E`, and `0x03F`. The chunk ends in the middle of a repeated RF indexed programming sequence at line 11730.

## Dependencies

Direct includes:

- `main.h`: provides `struct rtw_dev`, `struct rtw_table`, `rtw_load_table()`, chip metadata, and RFE structures.
- `phy.h`: provides table declaration macros, parser/callback prototypes, `struct rtw_phy_pg_cfg_pair`, RF path constants, masks, and PHY helper declarations.
- `rtw8822c.h`: chip-specific declarations used elsewhere in this source file; not materially exercised by the completed tables in this chunk.
- `rtw8822c_table.h`: extern declarations for the generated table descriptors.

Runtime dependencies outside this chunk:

- `rtw_parse_tbl_phy_cond()`, `rtw_parse_tbl_bb_pg()`, `rtw_phy_cfg_mac()`, `rtw_phy_cfg_agc()`, `rtw_phy_cfg_bb()`, and `rtw_phy_cfg_rf()` in `phy.c`;
- `rtw8822c_hw_spec` and `rtw8822c_rfe_defs` in `rtw8822c.c`;
- later portions of `rtw8822c_table.c` for the rest of `rtw8822c_rf_a[]`, all of `rtw8822c_rf_b[]`, transmit-power-limit tables, DPK tables, and MP calibration initialization.

## Risks And Edge Cases

- `rtw8822c_rf_a[]` is intentionally split by the requested range. Any report or transformation that treats line 11730 as the end of RF-A would create a malformed table and lose the eventual `rtw8822c_rf_a_tbl` descriptor.
- The `u32` conditional table format is positional. Adding or deleting one word can desynchronize address/data pairs or condition/condition2 pairs and cause broad hardware misconfiguration.
- Many repeated writes are not duplicates in the ordinary sense; they are command streams to indexed RF/BB registers. Deduplication or sorting would change hardware behavior.
- The `rtw8822c_mac_tbl` descriptor has size zero. Consumers must tolerate an empty table; the existing parser does because its loop end is equal to its start.
- The BB power-group table relies on parser knowledge of specific register addresses. Unknown addresses trigger warnings in the rate-decoding helper and may silently leave rate offsets unchanged.
- RFE selection connects this chunk to later power-limit tables: `RTW_DEF_RFE(8822c, 0, 0, 0)` and `RTW_DEF_RFE(8822c, 0, 5, 0)` reference `rtw8822c_bb_pg_type0_tbl` from this chunk but `rtw8822c_txpwr_lmt_type0_tbl` and `rtw8822c_txpwr_lmt_type5_tbl` from later chunks.

## Unresolved Cross-Chunk References

- Completion of `rtw8822c_rf_a[]` and declaration of `rtw8822c_rf_a_tbl` occur after line 11730.
- `rtw8822c_rf_b[]` and `rtw8822c_rf_b_tbl` are later in the same file and are loaded alongside RF-A through `chip->rf_tbl[]`.
- `rtw8822c_txpwr_lmt_type0_tbl` and `rtw8822c_txpwr_lmt_type5_tbl` are required by `rtw8822c_rfe_defs` but are outside this chunk.
- `rtw8822c_dpk_afe_no_dpk_tbl`, `rtw8822c_dpk_afe_is_dpk_tbl`, `rtw8822c_dpk_mac_bb_tbl`, and `rtw8822c_array_mp_cal_init_tbl` are declared later and affect RF calibration flows outside the normal AGC/BB/RF table load sequence.


### chunk_e2879a7fe39f_0002 lines 11731-21779

# Chunk Research: chunk_e2879a7fe39f_0002

Source path: `sources/linux/drivers/net/wireless/realtek/rtw88/rtw8822c_table.c`
Line range: 11731-21779

## Scope And Position

This chunk is a partial view of the oversized Realtek RTL8822C PHY/RF table source. It starts in the middle of `static const u32 rtw8822c_rf_a[]`, covers the end of that array at line 21352, the export-style table declaration `RTW_DECL_TABLE_RF_RADIO(rtw8822c_rf_a, A)` at line 21354, and the first 424 lines of `static const u32 rtw8822c_rf_b[]` beginning at line 21356.

The chunk contains no executable C functions of its own. Its behavior is data-driven: the arrays are consumed through `struct rtw_table` descriptors produced by the `RTW_DECL_TABLE_RF_RADIO` macro, then interpreted by the common rtw88 PHY conditional table parser and RF register writer.

## APIs And Exported Objects

- `rtw8822c_rf_a[]` is a file-local `u32` table defined before this chunk and terminated in this chunk at line 21352.
- `RTW_DECL_TABLE_RF_RADIO(rtw8822c_rf_a, A)` creates the externally visible `const struct rtw_table rtw8822c_rf_a_tbl`. Per `phy.h`, this descriptor points at `rtw8822c_rf_a`, stores `ARRAY_SIZE(rtw8822c_rf_a)`, uses `rtw_parse_tbl_phy_cond` as `.parse`, uses `rtw_phy_cfg_rf` as `.do_cfg`, and sets `.rf_path = RF_PATH_A`.
- `rtw8822c_rf_b[]` is introduced in this chunk. The matching `RTW_DECL_TABLE_RF_RADIO(rtw8822c_rf_b, B)` occurs after this chunk, so this range only sees the start of the data array, not its descriptor.
- `rtw8822c_table.h` declares both `rtw8822c_rf_a_tbl` and `rtw8822c_rf_b_tbl` for use by the chip driver.
- `rtw8822c.c` wires these descriptors into chip info as `.rf_tbl = {&rtw8822c_rf_b_tbl, &rtw8822c_rf_a_tbl}`. `rtw_phy_load_tables()` later iterates `chip->rf_tbl[rf_path]` for `rf_path < hal.rf_path_num` and calls `rtw_load_table()` on each descriptor.

## Table Encoding Visible In This Chunk

Normal table entries are register/value pairs:

- Examples: `0x033, value`, `0x03E, value`, `0x03F, value`, `0x0EF, value`, `0x0EE, value`, `0x08E, value`.
- For RF tables, `rtw_phy_cfg_rf()` sends these to `rtw_write_rf(rtwdev, tbl->rf_path, addr, RFREG_MASK, data)` and then delays with `udelay(1)`.
- Special delay pseudo-addresses are visible in the tail of `rtw8822c_rf_a`: `0x0FE` maps to `usleep_range(100, 110)` and `0xFFE` maps to `msleep(50)` in `rtw_phy_cfg_rf()`.

Conditional markers are embedded in the same `u32` stream and are interpreted by `rtw_parse_tbl_phy_cond()`:

- `0x8f000000` is an `if`-style positive condition marker with wildcard-like condition fields.
- `0x9f000001`, `0x91000001`, `0x92000002`, and similar `0x9...` values are `elif`-style positive condition markers for cut/package/interface/RFE combinations.
- `0xA0000000` is an `else` marker.
- `0xB0000000` is an `endif` marker.
- The following words such as `0x00000000, 0x40000000, 0x00000000` are part of the condition tile layout, not ordinary RF writes.

Within this chunk, the RF A tail includes 57-58 occurrences of each common branch condition marker family, while the RF B prefix includes three full branch sets plus the beginning of a fourth. This density makes the chunk mostly a hardware profile matrix rather than straight-line initialization.

## Control Flow

The runtime control flow is external to this source range:

1. RTL8822C initialization calls `rtw_phy_load_tables()`.
2. The loader applies MAC, BB, AGC, optional BTG AGC, RFK, then each RF path table from `chip->rf_tbl`.
3. For this chip, RF path index 0 points at `rtw8822c_rf_b_tbl` and path index 1 points at `rtw8822c_rf_a_tbl`.
4. `rtw_load_table()` calls the descriptor parser.
5. `rtw_parse_tbl_phy_cond()` walks the table as condition/config tiles. It updates `is_matched` and `is_skipped` on positive/negative condition markers, and only invokes `tbl->do_cfg()` for normal entries inside the active branch.
6. `rtw_phy_cfg_rf()` performs the actual RF write or delay for each selected pair.

Inside this chunk, the visible control structure is:

- Lines 11731-13103 continue a conditional RF A block that began before this range. It completes a branch for `0x95000001` through `0x95000016`, then closes with `0xA0000000`/`0xB0000000`.
- Lines 13108-21255 contain many repeated RF A branch groups. Each group enumerates the same condition set: `0x8f000000`, `0x9f000001`, `0x91...`, `0x92...`, `0x93...`, `0x94...`, `0x95...`, then `0xA0000000` and `0xB0000000`.
- Lines 21326-21351 finish RF A with unconditional final writes and repeated `0x0EF` bank/mode selection around `0x033`, `0x03E`, and `0x03F`.
- Lines 21356-21425 start RF B with unconditional base writes, then a conditional branch group selecting `0x03F` values for different conditions.
- Lines 21426-21489 continue RF B with a branch group selecting `0x08E` values. The `0x91000001`/`0x91000002` cases use `0x000B9140`; most other visible conditions use `0x000A5540`.
- Lines 21490-21773 set additional RF B values and then run a conditional sequence that writes `0x0EE`, index register `0x033`, and data register `0x03F`. Most enumerated `0x91...` through `0x95...` conditions write `0x2A`, while wildcard/else cases write `0x3F`.
- Lines 21774-21779 begin another RF B conditional branch under `0x8f000000` and `0x0EF, 0x00010000`, but the body continues past this chunk.

## State And Data Effects

The chunk does not mutate C variables at compile time; all state effects occur when the table is parsed:

- RF register bank/page selector state is changed repeatedly through `0x0EF` and `0x0EE`.
- Index/data style RF programming uses `0x033` as an index selector followed by `0x03E` and/or `0x03F` payload writes. Many sequences set ranges of indexed RF subregisters, for example `0x033` values from `0x00` through `0x2f` in repeated groups.
- The RF A tail programs large matrices of values such as `0x00001C86`, `0x00001C02`, `0x00000F02`, `0x00000F00`, `0x00000086`, `0x00000002`, and multiple packed values ending in `...A4`, `...FF`, or calibration-like packed bitfields.
- The RF B prefix initializes path B with base RF registers `0x000`, `0x018`, `0x093`, bank register `0x0EF`, indexed register `0x033`, condition-selected data register `0x03F`, RF register `0x08E`, and front-end related register `0x085`.
- Parser-local state (`is_matched`, `is_skipped`, `pos_cond`, `pos_cond2`) determines which entries are applied for the current device condition stored in `hal->phy_cond` and `hal->phy_cond2`.

## Dependencies

- `rtw_phy_setup_phy_cond()` must have initialized `hal->phy_cond` from hardware facts: cut version, package, platform, HCI interface, and efuse RFE option. For non-8812A/8821A chips such as 8822C, `check_positive()` requires exact `cond.rfe == drv_cond.rfe` when the condition carries an RFE value.
- `rtw_parse_tbl_phy_cond()` depends on `union phy_table_tile` matching `struct phy_cfg_pair`; it treats the `u32` array as paired words and condition bitfields.
- `RTW_DECL_TABLE_RF_RADIO` depends on `ARRAY_SIZE(name)` being even enough for parser pairing. A missing or extra `u32` would desynchronize all subsequent entries.
- `rtw_phy_cfg_rf()` depends on a valid `tbl->rf_path`, `RFREG_MASK`, and `rtw_write_rf()`. The RF A descriptor sets path A; RF B's descriptor is expected after this chunk to set path B.
- The chip's `rf_path_num` controls whether both tables are loaded. The chunk assumes the surrounding 8822C chip configuration and hardware path count are coherent.
- The table values are vendor-calibration constants with no local symbolic names, so their semantic correctness depends on the original Realtek table contract and the parser's condition encoding.

## Risks

- This chunk starts inside an active RF A branch body. Without the previous chunk, the opening condition for lines 11731-11779 is unresolved; interpreting those first writes as unconditional would be wrong.
- This chunk ends inside an RF B branch body. Lines 21774-21779 begin a conditional block whose remaining writes and closing markers are in the next chunk.
- The RF A/RF B boundary is inside this range. A merge step must preserve that `rtw8822c_rf_a[]` closes at line 21352 and that `rtw8822c_rf_b[]` starts at line 21356; treating the whole chunk as one array would misrepresent both descriptors.
- Conditional marker words look like normal `u32` constants. Any report or transformation that counts all pairs as direct register writes will overstate writes and ignore branch pruning.
- The high repetition of condition blocks makes manual edits risky. A one-word insertion/deletion can shift the parser's two-word tile alignment, leading to wrong RF register programming at runtime.
- RF writes are hardware-sensitive and include delays. Removing `0x0FE`/`0xFFE` pseudo-address entries or reordering bank/index/data sequences can alter timing or write to the wrong RF bank.
- The visible RF path mapping is counterintuitive: `rtw8822c.c` lists B before A in `.rf_tbl`. Cross-file summaries must avoid assuming array declaration order matches load order.

## Unresolved Cross-Chunk References

- The declaration and early contents of `rtw8822c_rf_a[]` are before line 11731. The active condition context for the first entries in this chunk must be recovered from the previous chunk.
- The full `rtw8822c_rf_b[]` body and its `RTW_DECL_TABLE_RF_RADIO(rtw8822c_rf_b, B)` descriptor are after line 21779. The RF B table is only partially visible here.
- The final meaning of the hardware constants needs the surrounding Realtek RF table specification or later per-file synthesis; this chunk exposes patterns and consumers but not symbolic hardware field names.
- Full initialization ordering also depends on other tables in this file (`rtw8822c_mac`, `rtw8822c_bb`, `rtw8822c_agc`, RFK/DPK tables) and on the 8822C power-on path in `rtw8822c.c`.


### chunk_83edb7a434ae_0003 lines 21780-33745

# Chunk Research: chunk_83edb7a434ae_0003

Source path: `sources/linux/drivers/net/wireless/realtek/rtw88/rtw8822c_table.c`  
Line range: 21780-33745

## Scope

This chunk is a middle slice of the `static const u32 rtw8822c_rf_b[]` radio-table initializer. The table begins at line 21356 and is exported as `rtw8822c_rf_b_tbl` by `RTW_DECL_TABLE_RF_RADIO(rtw8822c_rf_b, B)` at line 39822, so both requested boundaries fall inside the same oversized RF path B data object.

The chunk contains no C functions, local variables, structs, loops, or direct calls. Its operational content is a stream of 32-bit words interpreted by the common rtw88 PHY table parser as either conditional table markers or RF register address/data pairs. The visible data programs RTL8822C RF path B and is heavily repetitive across package/cut/RFE condition combinations.

## APIs And Data Defined

No new standalone API symbol is declared inside this line range. The visible data contributes to the enclosing API symbol:

- `rtw8822c_rf_b[]`: static `u32` array containing conditional RF configuration entries for path B.
- `rtw8822c_rf_b_tbl`: generated later by `RTW_DECL_TABLE_RF_RADIO(rtw8822c_rf_b, B)`, outside this chunk, exposing the array through the generic `struct rtw_table` interface.

The declaration macro resolves through `RTW_DECL_TABLE_PHY_COND_CORE` in `phy.h` to a `struct rtw_table` with:

- `.data = rtw8822c_rf_b`
- `.size = ARRAY_SIZE(rtw8822c_rf_b)`
- `.parse = rtw_parse_tbl_phy_cond`
- `.do_cfg = rtw_phy_cfg_rf`
- `.rf_path = RF_PATH_B`

The visible RF register address words are mostly selector/data-port style writes:

- `0x033` and `0x03F` dominate the range, appearing as paired selector and value writes for many indexed RF settings.
- `0x03E` and `0x030` appear in large repeated programming blocks around the middle/later part of the chunk.
- `0x0EF` gates or selects RF pages/banks before and after repeated indexed writes.
- Less frequent RF addresses include `0x063`, `0x0EE`, `0x0FE`, `0x08A`, `0x08B`, `0x061`, `0x062`, and `0x01B`.

The condition marker families visible in this chunk include `0x8f000000`, `0x9f000001`, `0x91000001`, `0x91000002`, `0x92000001`, `0x92000002`, `0x93000001` through `0x93000006`, `0x93000015`, `0x93000016`, `0x94000001` through `0x94000006`, `0x94000015`, `0x94000016`, `0x95000001` through `0x95000006`, `0x95000015`, `0x95000016`, plus `0xA0000000` and `0xB0000000`. These are not RF register writes; they are parsed as positive/negative condition tiles by `rtw_parse_tbl_phy_cond`.

## Control Flow

There is no native C control flow in this chunk. Runtime control flow is supplied by `rtw_parse_tbl_phy_cond()` in `phy.c`.

The parser views the `u32` array as `union phy_table_tile` entries. Each tile is either:

- a `struct phy_cfg_pair` with `{ addr, data }`, or
- a packed condition tile containing `struct rtw_phy_cond` and `struct rtw_phy_cond2`.

Condition words with `pos` set update the pending positive condition, and following words with `neg` set cause `check_positive()` to compare that condition against `rtwdev->hal.phy_cond` and `rtwdev->hal.phy_cond2`. If the condition matches, subsequent address/data pairs are applied until another condition branch changes the parser state. `BRANCH_IF`, `BRANCH_ELIF`, `BRANCH_ELSE`, and `BRANCH_ENDIF` are encoded in the condition word bitfields, not as C statements in this file.

When a visible address/data pair is selected, `rtw_phy_cfg_rf()` applies it to RF path B through:

- `rtw_write_rf(rtwdev, RF_PATH_B, addr, RFREG_MASK, data)`
- a `udelay(1)` after normal RF writes

The special RF delay addresses handled by `rtw_phy_cfg_rf()` are `0xffe` and `0xfe`. This chunk contains a visible `0x0FE` pair, which is address `0xfe` in numeric terms if parsed as a normal pair, so it would trigger the `usleep_range(100, 110)` delay path rather than an RF write. The line range does not show `0xffe`.

Within the requested range, the data stream proceeds through repeated conditional blocks:

- The opening lines continue a pre-existing indexed `0x033`/`0x03F` programming sequence that began before line 21780.
- Lines around 22554, 23333, 24111, 24889, 25667, 26445, 30960, 32013, 32406, and 33123 show `0xA0000000`/`0xB0000000` branch delimiters or else/endif-style condition markers between repeated groups.
- Around lines 26550-31107, the chunk contains long per-condition blocks that program many `0x033` indices with `0x03E` and `0x03F` values, using the same broad condition family.
- Around lines 31176-32013, the chunk switches to shorter condition blocks using `0x030` writes after setup writes to `0x0EF`.
- Around lines 32433-33745, the visible block returns to compact `0x033`/`0x03F` indexed tables for multiple condition variants.

## State And Data Effects

The chunk has no software-side mutable state of its own. Its effects occur only when the enclosing table is loaded through `rtw_load_table()`.

At runtime, selected entries write RTL8822C RF path B state. The visible register writes appear to configure indexed RF calibration/configuration values, page/bank selection through `0x0EF`, and repeated per-condition tables for hardware cuts, packages, interfaces, and RFE variants. Because `rtw_phy_cfg_rf()` writes with `RFREG_MASK`, each selected address/data pair is a full masked RF-register write as understood by the rtw88 RF access layer.

The parser carries condition state across the linear array. That matters at this chunk's boundaries:

- The chunk starts mid-block, after a condition and several register writes that began in the previous chunk.
- The chunk ends on a complete condition marker line for `0x95000005` but before the register writes guarded by that marker, so the actual effects of that final visible condition are outside this chunk.

## Dependencies

- `rtw8822c_table.c` includes `rtw8822c.h` and `rtw8822c_table.h`, which make the table declarations visible to the RTL8822C driver.
- `rtw8822c_table.h` declares `extern const struct rtw_table rtw8822c_rf_b_tbl`.
- `phy.h` defines `RTW_DECL_TABLE_RF_RADIO()` and the `RTW_DECL_TABLE_PHY_COND_CORE()` initializer used later to turn `rtw8822c_rf_b[]` into a loadable `struct rtw_table`.
- `main.h` defines `struct rtw_table`, `rtw_load_table()`, `struct rtw_phy_cond`, `struct rtw_phy_cond2`, and branch constants used by the parser.
- `phy.c` provides `rtw_parse_tbl_phy_cond()`, `check_positive()`, and `rtw_phy_cfg_rf()`.
- Driver initialization paths load RF tables from `rtwdev->chip->rf_tbl[rf_path]`; for RTL8822C, the path B entry resolves to `rtw8822c_rf_b_tbl` outside this chunk.
- Hardware semantics for RF addresses such as `0x033`, `0x03E`, `0x03F`, `0x0EF`, and `0x030` are not defined in this C file. They depend on Realtek RTL8822C RF register documentation and the rtw88 RF access backend.

## Risks And Invariants

- The table must remain an even sequence of 32-bit words because `rtw_parse_tbl_phy_cond()` treats pairs of `u32` values as one parser tile.
- Condition marker words must not be mistaken for register address/data pairs. A malformed `pos`/`neg` bit pattern can change parser state and cause a large block of RF writes to be skipped or applied to the wrong hardware variant.
- The repeated condition families are easy to corrupt by copy/paste or generator drift. A wrong suffix such as `0x93000005` versus `0x95000005` can silently select the wrong package/RFE/cut-specific values.
- Indexed writes to `0x033` followed by data writes to `0x03E` or `0x03F` appear order-sensitive. Reordering or deleting selector writes can redirect subsequent data to the wrong RF index.
- Page/bank writes to `0x0EF` bracket many groups. Missing restoration to `0x00000000` or using the wrong page value can make later RF writes target an unintended register page.
- Delay pseudo-register handling is parser-dependent. A visible `0x0FE` pair is handled specially by `rtw_phy_cfg_rf()`; treating it as an ordinary RF register write in another parser would change timing and behavior.
- This is RF path B only. Assuming symmetry with `rtw8822c_rf_a[]` without checking path-specific values risks breaking antenna-chain calibration or receive/transmit path setup.
- Since the source is generated-style numeric data, ordinary compiler type checking cannot validate the hardware meaning of values such as `0x000FF3A0`, `0x000773E8`, `0x0002C010`, or `0x00000CF7`.

## Unresolved Cross-Chunk References

- The declaration of `rtw8822c_rf_b[]`, its initial unconditional RF setup, and early condition blocks are before line 21780.
- The active condition and selector/data sequence at the start of this chunk begins in the previous chunk; line 21780 is not a logical table boundary.
- The condition marker at line 33745 is visible, but its guarded RF writes begin after this chunk.
- The rest of `rtw8822c_rf_b[]`, its closing brace, and `RTW_DECL_TABLE_RF_RADIO(rtw8822c_rf_b, B)` are after this chunk.
- The corresponding RF path A table `rtw8822c_rf_a[]` is outside this range and is needed to compare path A/path B differences.
- The chip-info assignment that associates RTL8822C RF path B with `rtw8822c_rf_b_tbl` is outside this source slice.
- Exact meanings of the condition words require the runtime `rtwdev->hal.phy_cond` and `phy_cond2` values, which are populated elsewhere from interface, cut, package, platform, and RFE information.


### chunk_8c7e3250ceb6_0004 lines 33746-43415

# Chunk Research: chunk_8c7e3250ceb6_0004

Source path: `sources/linux/drivers/net/wireless/realtek/rtw88/rtw8822c_table.c`
Line range: 33746-43415

## Scope

This chunk is a data-table slice from the Realtek RTW88 RTL8822C PHY/RF table source. It starts in the middle of the `static const u32 rtw8822c_rf_b[]` radio table, closes and exports that table, defines and exports all of `rtw8822c_txpwr_lmt_type0[]`, then starts `rtw8822c_txpwr_lmt_type5[]` and ends before that type5 table is complete.

The chunk contains no ordinary C functions and no explicit C loops or branches. Its behavior is driven by parser callbacks attached through `RTW_DECL_TABLE_RF_RADIO()` and `RTW_DECL_TABLE_TXPWR_LMT()`.

## APIs And Data Defined

- `rtw8822c_rf_b[]`: the chunk covers the tail of a `u32` PHY-condition/RF configuration stream that began at line 21356. In this visible tail, numeric entries alternate between condition/control words and RF register/data pairs such as register `0x033` index selects, `0x03F` data writes, `0x0EF` bank/path selectors, `0x0EE`, `0x0FE`, `0x092`, `0x08F`, `0x088`, and `0x019`. The table ends at line 39820.
- `rtw8822c_rf_b_tbl`: declared at line 39822 by `RTW_DECL_TABLE_RF_RADIO(rtw8822c_rf_b, B)`. This produces a `const struct rtw_table` with `.data = rtw8822c_rf_b`, `.size = ARRAY_SIZE(rtw8822c_rf_b)`, `.parse = rtw_parse_tbl_phy_cond`, `.do_cfg = rtw_phy_cfg_rf`, and `.rf_path = RF_PATH_B`.
- `rtw8822c_txpwr_lmt_type0[]`: a complete transmit-power-limit table at lines 39824-42165. It contains 2,341 `struct rtw_txpwr_lmt_cfg_pair` rows. Each row is `{ regd, band, bw, rs, ch, txpwr_lmt }`, matching the definition in `phy.h`.
- `rtw8822c_txpwr_lmt_type0_tbl`: declared at line 42167 by `RTW_DECL_TABLE_TXPWR_LMT(rtw8822c_txpwr_lmt_type0)`. This exports the type0 power-limit table through `rtw_parse_tbl_txpwr_lmt`.
- `rtw8822c_txpwr_lmt_type5[]`: starts at line 42169. The requested range includes its first 1,247 visible rows through line 43415, but the table continues past the chunk and closes at line 43535. The visible rows use the same `{ regd, band, bw, rs, ch, txpwr_lmt }` layout as type0.

The public declarations for the table objects are in `rtw8822c_table.h`: `rtw8822c_rf_b_tbl`, `rtw8822c_txpwr_lmt_type0_tbl`, and `rtw8822c_txpwr_lmt_type5_tbl`.

## Control Flow

For `rtw8822c_rf_b_tbl`, runtime loading goes through `rtw_load_table()`, which calls `tbl->parse`. The RF declaration macro wires this to `rtw_parse_tbl_phy_cond()`. That parser views the `u32` array as two-word tiles, interprets tiles with `pos`/`neg` condition bits as branch metadata, and calls `tbl->do_cfg` only for matched configuration tiles. For RF radio tables, `tbl->do_cfg` is `rtw_phy_cfg_rf()`, which writes the selected RF path register or applies delay pseudo-registers (`0xffe` and `0xfe`). In this table, line 39822 binds the stream specifically to RF path B.

For the transmit-power-limit tables, `RTW_DECL_TABLE_TXPWR_LMT()` wires parsing to `rtw_parse_tbl_txpwr_lmt()`. That parser iterates every `rtw_txpwr_lmt_cfg_pair`, records which regulatory domains are configured, and calls `rtw_phy_set_tx_power_limit()` with the row's regulatory domain, band, bandwidth, rate section, channel, and signed power-limit value. After the direct rows are consumed, missing regulatory domains are filled from an alternative regulatory domain or from world-wide (`RTW_REGD_WW`), then `rtw_xref_txpwr_lmt()` cross-references the resulting limit table.

Selection between type0 and type5 is outside this chunk. In `rtw8822c.c`, `rtw8822c_rfe_defs[]` maps most visible RFE options to `RTW_DEF_RFE(8822c, 0, 0, 0)` and RFE option 5 to `RTW_DEF_RFE(8822c, 0, 5, 0)`, so type0 and type5 are alternative board/RFE-specific transmit-power-limit datasets.

## State And Data Effects

- The arrays are immutable `static const` data and perform no writes by themselves.
- Loading `rtw8822c_rf_b_tbl` mutates hardware RF state for path B through `rtw_write_rf()`. The chunk's RF data includes long repeated condition-gated sequences for RF register programming, including channel/band/rate-dependent-looking groups keyed by condition words such as `0x8f000000`, `0x9f000001`, `0x91000001`, `0x92000002`, `0x93000015`, `0x94000016`, `0x95000006`, `0xA0000000`, and `0xB0000000`.
- Loading `rtw8822c_txpwr_lmt_type0_tbl` populates the driver's in-memory transmit-power-limit state for the type0 RFE configuration. Visible rows cover regulatory-domain ids including `0` through `11`, bands `0` and `1`, bandwidth ids including `0`, `1`, and `2`, rate-section ids through at least `5`, and many 2.4 GHz and 5 GHz channel numbers.
- Loading `rtw8822c_txpwr_lmt_type5_tbl` has the same state effect for the type5 RFE configuration, but this chunk only contains the beginning and middle of that table. Later rows outside the chunk are needed for the final dataset and exported table object.
- In power-limit rows, `txpwr_lmt` is an `s8`. Values such as `127` are data values accepted by the parser and likely act as a sentinel or maximum/no-limit marker in downstream power-limit logic; they are not comments or missing data.

## Dependencies

- `RTW_DECL_TABLE_RF_RADIO()` and `RTW_DECL_TABLE_TXPWR_LMT()` are defined in `phy.h`. They build `struct rtw_table` wrappers used by `rtw_load_table()`.
- `struct rtw_table` is defined in `main.h` and carries the table data pointer, element count, parser callback, optional config callback, and RF path.
- RF table parsing depends on `rtw_parse_tbl_phy_cond()`, `struct rtw_phy_cond`, `struct rtw_phy_cond2`, and the `union phy_table_tile` interpretation in `phy.c`. The parser assumes the `u32` stream is made of two-word tiles and condition/config encodings fit the bitfields.
- RF register writes depend on `rtw_phy_cfg_rf()`, `rtw_write_rf()`, and `RFREG_MASK`. Delay pseudo-registers are recognized by the RF config callback rather than by this table.
- Power-limit parsing depends on `struct rtw_txpwr_lmt_cfg_pair`, `rtw_parse_tbl_txpwr_lmt()`, `rtw_phy_set_tx_power_limit()`, regulatory-domain helpers such as `rtw_regd_has_alt()`, and `rtw_xref_txpwr_lmt()`.
- Chip integration depends on `rtw8822c.c`: `.rf_tbl = { &rtw8822c_rf_b_tbl, &rtw8822c_rf_a_tbl }` attaches the RF tables to the chip info, while `rtw8822c_rfe_defs[]` attaches `rtw8822c_txpwr_lmt_type0_tbl` or `rtw8822c_txpwr_lmt_type5_tbl` according to efuse RFE option.

## Risks And Invariants

- The chunk starts mid-array. The opening declaration, early RF-B register writes, and earlier condition context are outside the requested lines; any syntax or table-size analysis must include lines before 33746.
- The RF stream is position-sensitive. Reordering or deleting repeated-looking register/data pairs can change conditional branch pairing, RF bank selection, or path-B programming order.
- `rtw_parse_tbl_phy_cond()` computes the number of two-word tiles from `tbl->size / 2`; the RF `u32` array must remain an even-length sequence. A single added or removed `u32` corrupts every following tile interpretation.
- Condition words are encoded as data. Values that look like plain constants, including `0xA0000000` and `0xB0000000`, are part of parser control flow and should not be normalized without understanding `struct rtw_phy_cond` bitfields.
- RF pseudo-register delay entries (`0x0FE`, and any `0xffe`/`0xfe` encoded after tile interpretation) affect timing during hardware setup. Removing duplicated-looking delay entries can create hardware bring-up races.
- Transmit-power-limit rows are exhaustive calibration/regulatory data. The row order is not semantically important to C syntax, but parser side effects and fallback coverage depend on preserving all rows for each regulatory domain/band/bandwidth/rate/channel combination.
- Type0 and type5 tables are not interchangeable. Type5 visibly omits several type0 regulatory-domain ids in early groups and uses different limits for many otherwise similar tuples.
- `127` and low values such as `4`, `8`, `28`, or `30` are valid signed byte table values. Treating them as malformed extremes would produce wrong regulatory behavior.
- The requested range ends before `rtw8822c_txpwr_lmt_type5[]` closes. Editing only this chunk's visible type5 prefix can leave inconsistencies with the tail rows and the declaration at line 43537.

## Unresolved Cross-Chunk References

- The start of `rtw8822c_rf_b[]` at line 21356 and lines 21356-33745 are outside this chunk. They are required to understand the full RF-B programming sequence and any active condition nesting at the chunk boundary.
- `rtw8822c_rf_a[]` and its declaration are outside this chunk. Chip info loads `rf_tbl` as `{ B, A }`, so path ordering and symmetry require cross-checking the RF-A table.
- The tail of `rtw8822c_txpwr_lmt_type5[]` at lines 43416-43535 and the export at line 43537 are outside the requested range. The full type5 table cannot be validated from this chunk alone.
- The next table, `rtw8822c_dpk_afe_no_dpk[]`, begins at line 43539 and is outside this chunk.
- The meanings of numeric regulatory domain ids, band ids, bandwidth ids, and rate-section ids are defined elsewhere in the RTW88 stack and mac80211/regulatory code, not in this source range.
- Hardware-specific meanings for RF registers `0x033`, `0x03F`, `0x0EF`, `0x092`, and related values are not decoded in this table file; they require RTL8822C RF register documentation or driver helper context outside the chunk.


### chunk_004cfba5ba10_0005 lines 43416-46105

# Chunk Research: chunk_004cfba5ba10_0005

Source path: `sources/linux/drivers/net/wireless/realtek/rtw88/rtw8822c_table.c`
Line range: 43416-46105

## Scope

This chunk is the end of the Realtek RTL8822C table source. It contains the tail of the `rtw8822c_txpwr_lmt_type5` transmit-power limit table, complete DPK register tables, and the full `rtw8822c_array_mp_cal_init` RF calibration initialization table. There is no ordinary executable function body in this chunk; behavior is exposed through `struct rtw_table` instances generated by declaration macros.

## APIs and Exported Table Objects

- `rtw8822c_txpwr_lmt_type5_tbl` is emitted at line 43537 by `RTW_DECL_TABLE_TXPWR_LMT(rtw8822c_txpwr_lmt_type5)`. The underlying array begins in an earlier chunk at line 42169 and ends here at line 43535. The generated table uses `rtw_parse_tbl_txpwr_lmt` as its parser.
- `rtw8822c_dpk_afe_no_dpk_tbl` is emitted at line 43577 from `rtw8822c_dpk_afe_no_dpk[]` at lines 43539-43575. It is a DPK-specific register write table parsed by `rtw8822c_parse_tbl_dpk`.
- `rtw8822c_dpk_afe_is_dpk_tbl` is emitted at line 43621 from `rtw8822c_dpk_afe_is_dpk[]` at lines 43579-43619. It is also parsed by `rtw8822c_parse_tbl_dpk`.
- `rtw8822c_dpk_mac_bb_tbl` is emitted at line 43640 from `rtw8822c_dpk_mac_bb[]` at lines 43623-43638 and is parsed by `rtw8822c_parse_tbl_dpk`.
- `rtw8822c_array_mp_cal_init_tbl` is emitted at line 46105 from `rtw8822c_array_mp_cal_init[]` at lines 43642-46103. It is declared with `RTW_DECL_TABLE_PHY_COND(..., rtw_phy_cfg_bb)`, so it is parsed by `rtw_parse_tbl_phy_cond` and applies register writes through `rtw_phy_cfg_bb`.
- These table objects are declared externally in `rtw8822c_table.h`; visible consumers in `rtw8822c.c` load the DPK tables during DPK setup and assign `rtw8822c_array_mp_cal_init_tbl` to the chip info `rfk_init_tbl` hook.

## Data Layout and Semantics

- Lines 43416-43535 continue six-field `struct rtw_txpwr_lmt_cfg_pair` entries for regulatory/RFE type 5 power limits. The values are arranged by repeated combinations of band/rate/bandwidth/channel-group-like fields and final power-limit values; `127` appears frequently and likely represents an unconstrained/sentinel maximum in the parser contract.
- DPK arrays use flat triples: register address, bit mask, value. The masks use kernel bit macros such as `BIT(7)`, `MASKDWORD`, and `GENMASK(...)`, so the parser must preserve macro-expanded mask width exactly.
- `rtw8822c_dpk_afe_no_dpk[]` clears bit 7 at `0x18a4` and `0x41a4`, writes `0xffa1005e` to `0x1c38`, and programs two mirrored RF/AFE register spaces around `0x1830` and `0x4130`.
- `rtw8822c_dpk_afe_is_dpk[]` writes full-mask values to `0x1c38`, repeats staged `0x1830` and `0x4130` writes with values ending in `f0001`, then sets bit 7 at `0x18a4` and `0x41a4`.
- `rtw8822c_dpk_mac_bb[]` sets MAC/BB control bits on both RF paths, including path-paired addresses around `0x18xx` and `0x41xx`, and also sets global registers `0x1e24`, `0x1d58`, `0x1a14`, `0x80c`, and `0x824`.
- `rtw8822c_array_mp_cal_init[]` is a long sequence of address/value pairs. It starts with repeated register-bank selection writes to `0x1b00`, programs common calibration registers under `0x1b04` through `0x1bec`, then writes large indexed sequences through selector/data style pairs such as `0x1b4c`/`0x1b50`, `0x1b58`/`0x1b5c`, and a very large `0x1b80` stream.

## Control Flow

- This chunk contributes data-driven control flow rather than direct branches. `rtw_load_table(rtwdev, tbl)` dispatches to each table object's `parse` callback.
- The DPK AFE path is selected outside this chunk: `rtw8822c_dpk_afe_setting(rtwdev, bool is_do_dpk)` loads `rtw8822c_dpk_afe_is_dpk_tbl` when DPK is actively being done and `rtw8822c_dpk_afe_no_dpk_tbl` otherwise.
- The DPK MAC/BB table is loaded by `rtw8822c_dpk_mac_bb_setting()` after pausing TX.
- `rtw8822c_array_mp_cal_init_tbl` is installed as `.rfk_init_tbl` in the 8822C chip info, so it participates in RF calibration initialization through the generic rtw88 table loading path.
- The `RTW_DECL_TABLE_PHY_COND` declaration means the MP calibration array may include the same conditional table markers used by other PHY tables. In this chunk, the visible stream is mostly direct address/value pairs and ends with `0x1b80` writes at lines 46101-46102 before the array closes.

## State and Side Effects

- All arrays are `static const`, so this chunk stores immutable firmware/driver calibration data in the kernel image.
- Runtime state changes happen only when generic or RTL8822C-specific parsers consume the generated `struct rtw_table` objects. Side effects are MMIO/register writes and masked writes to MAC, BB, AFE, and calibration registers.
- The DPK tables affect dual RF path state: `0x18xx` and `0x41xx` address ranges appear as mirrored path-specific register blocks.
- The MP calibration table repeatedly writes the same addresses with changing values. Ordering is significant: selector registers are written immediately before their associated data registers, so deduplication or sorting would break semantics.

## Dependencies

- Depends on `main.h` for `struct rtw_table`, `rtw_load_table`, and common driver types.
- Depends on `phy.h` for `RTW_DECL_TABLE_TXPWR_LMT`, `RTW_DECL_TABLE_PHY_COND`, `rtw_parse_tbl_txpwr_lmt`, `rtw_parse_tbl_phy_cond`, and `rtw_phy_cfg_bb`.
- Depends on `rtw8822c.h` for `RTW_DECL_TABLE_DPK` and `rtw8822c_parse_tbl_dpk`.
- Depends on Linux bit-mask macros (`BIT`, `GENMASK`, `MASKDWORD`) and array sizing (`ARRAY_SIZE`) through included driver/kernel headers.
- External integration depends on `rtw8822c_table.h` declarations and `rtw8822c.c` consumers.

## Risks and Maintenance Notes

- The line range starts in the middle of `rtw8822c_txpwr_lmt_type5[]`; any standalone review of this chunk must merge with the previous chunk to understand the full table shape and its regulatory type mapping.
- The DPK tables are raw hardware programming sequences with little semantic annotation. Single-value changes can alter calibration behavior for one or both RF paths and may be difficult to catch without hardware testing.
- The `rtw8822c_array_mp_cal_init[]` table relies heavily on write ordering and repeated selector/data writes. Mechanical cleanup, duplicate removal, or numeric normalization can be unsafe.
- Mixed-case hexadecimal literals appear in the table (`0x1b2C`, `0x1b3C`, `0x0A8a0000`, etc.). This is syntactically valid, but generated comparisons or scripts should normalize values before diffing.
- Table sizes are derived with `ARRAY_SIZE`; malformed entry counts would not be caught by type checking alone because most arrays are flat `u32` streams parsed by convention.
- Many values appear to be vendor calibration constants with no local symbolic names. The main verification path is likely compile-time build plus runtime hardware calibration validation, not unit tests.

## Unresolved Cross-Chunk References

- The start, full dimensions, and semantic fields of `rtw8822c_txpwr_lmt_type5[]` are in the previous chunk beginning at line 42169.
- The implementations of `rtw_parse_tbl_txpwr_lmt`, `rtw_parse_tbl_phy_cond`, `rtw_phy_cfg_bb`, and `rtw8822c_parse_tbl_dpk` are outside this chunk and determine exact tuple interpretation.
- The complete DPK procedure surrounding these tables is in `rtw8822c.c`; this chunk only shows the static register scripts it consumes.
- The final merged file report should reconcile this chunk with earlier table chunks for MAC, AGC, BB, RF path A/B, BB power-gain, and type 0/type 5 transmit-power-limit coverage.

