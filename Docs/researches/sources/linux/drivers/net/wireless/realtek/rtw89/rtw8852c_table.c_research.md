# Research: sources/linux/drivers/net/wireless/realtek/rtw89/rtw8852c_table.c

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_f313a58451cf_0001: lines 1-8653
- chunk_2f02c3de8151_0002: lines 8654-17859
- chunk_c468dc12cb85_0003: lines 17860-26921
- chunk_ed57c4ed1706_0004: lines 26922-35034
- chunk_8b1f50945f8b_0005: lines 35035-41895
- chunk_8fc57ab292f5_0006: lines 41896-49282
- chunk_dbe343edc819_0007: lines 49283-57142
- chunk_3dca3b94b899_0008: lines 57143-57159

## Synthesized Findings

### chunk_f313a58451cf_0001 lines 1-8653

# Chunk Research: chunk_f313a58451cf_0001

Source path: `sources/linux/drivers/net/wireless/realtek/rtw89/rtw8852c_table.c`
Line range: 1-8653

## Scope

This chunk is the opening portion of the Realtek RTW89 RTL8852C PHY table source. It contains the file license/header includes, two complete baseband table arrays, and the beginning of the RF path-A register table:

- `rtw89_8852c_phy_bb_regs[]`, lines 9-1921, complete in this chunk.
- `rtw89_8852c_phy_bb_reg_gain[]`, lines 1923-2538, complete in this chunk.
- `rtw89_8852c_phy_radioa_regs[]`, beginning at line 2540 and still open at line 8653.

The file includes `phy.h`, `reg.h`, and `rtw8852c_table.h`. The local arrays are `static const struct rtw89_reg2_def`, where `struct rtw89_reg2_def` is a simple `{ u32 addr; u32 data; }` pair defined in `core.h`.

## APIs And Data Exposed

No functions are defined in this chunk. The visible API surface is data-only:

- The static arrays are later wrapped by exported `const struct rtw89_phy_table` objects near the end of the same source file, outside this chunk.
- `rtw8852c_table.h` declares the public table objects: `rtw89_8852c_phy_bb_table`, `rtw89_8852c_phy_bb_gain_table`, `rtw89_8852c_phy_radioa_table`, `rtw89_8852c_phy_radiob_table`, `rtw89_8852c_phy_nctl_table`, and other non-CR tables.
- `rtw8852c.c` wires the public objects into the chip descriptor: `.bb_table`, `.bb_gain_table`, `.rf_table`, and `.nctl_table`. In that descriptor, the RF table array is ordered `{&rtw89_8852c_phy_radiob_table, &rtw89_8852c_phy_radioa_table}` even though the public table objects themselves set their `rf_path`.

Within this chunk, entry counts by textual `{0x...,` pairs are approximately:

- `rtw89_8852c_phy_bb_regs[]`: 2061 register/data pairs.
- `rtw89_8852c_phy_bb_reg_gain[]`: 662 register/data pairs.
- `rtw89_8852c_phy_radioa_regs[]` portion through line 8653: 8051 register/data pairs.

## Control Flow

The chunk itself has no executable control flow beyond static initialization. Runtime behavior is controlled by generic PHY loaders in `phy.c`:

- `rtw89_phy_init_bb_reg()` selects the firmware-provided BB table if present, otherwise uses `chip->bb_table`, then calls `rtw89_phy_init_reg()` with `rtw89_phy_config_bb_reg()`.
- `rtw89_phy_init_bb_reg()` loads the BB gain table through `chip->phy_def->config_bb_gain`, which for AX-style chips decodes the synthetic gain-table address into packed fields.
- `rtw89_phy_init_rf_reg()` iterates RF paths, selects firmware-provided RF tables if present, otherwise uses `chip->rf_table[path]`, and calls `rtw89_phy_init_reg()`. For RTL8852C RF tables, the table wrapper uses `rtw89_phy_config_rf_reg_v1()`.
- `rtw89_phy_init_reg()` first scans a leading headline section. Addresses whose high nibble is `0xf` are package/CV/RFE headline selectors. It chooses a target by efuse RFE type and chip cut version, then interprets later high-nibble markers as conditional branches: `0x8` if, `0x9` elif, `0xa` else, `0xb` end, and `0x4` check.

The prominent marker pairs in this chunk, such as `0xF0FF0000`, `0xF03300FF`, `0x80ff0000`, `0x903300ff`, `0xA0000000`, `0xB0000000`, and `0x40000000`, are not ordinary MMIO/RF addresses. They are consumed by the generic table interpreter as headline, branch, branch end, or target-check metadata. Ordinary-looking BB addresses such as `0x4000`-range and `0x7000`-range entries are written by `rtw89_phy_write32()`. RF addresses such as `0x030`, `0x03F`, `0x10030`, and other small or extended RF encodings are written through the RF path-specific writer.

## State Mutated At Runtime

The static arrays are immutable, but the loaders mutate device state and hardware:

- BB entries are written to PHY/BB registers by `rtw89_phy_write32()`. If DBCC is enabled, the same BB table is replayed for PHY1 with a PHY0-to-PHY1 address offset.
- BB gain entries populate `rtwdev->bb_gain.ax`, including LNA/TIA gain error, RPL offsets, bypass values, and OP1DB values. The packed address fields encode config type, gain band, RF path, bandwidth, RX subcarrier start, or table subtype.
- RF path-A entries are written through `rtw89_phy_config_rf_reg_v1()`, which calls `rtw89_write_rf()` with `RFREG_MASK`. Extended RF entries with address `>= 0x100` are also accumulated into firmware H2C RF register pages.
- Conditional table metadata depends on `rtwdev->efuse.rfe_type`, `rtwdev->hal.cv`, and in some paths `rtwdev->hal.acv`.

## Dependencies

This chunk depends on several definitions and behaviors outside the chunk:

- `struct rtw89_reg2_def`, `struct rtw89_phy_table`, `enum rtw89_rf_path`, and chip descriptor fields from `core.h`.
- PHY table condition macros and helper accessors from `phy.h`: `get_phy_headline()`, `get_phy_target()`, `get_phy_compare()`, `get_phy_cond()`, `get_phy_cond_rfe()`, `get_phy_cond_cv()`, and condition constants.
- Register write helpers and RF masks from `phy.c`, `reg.h`, and related RTW89 core code.
- `rtw8852c_table.h` for external declarations consumed by RTL8852C chip setup and RFK code.
- Later portions of `rtw8852c_table.c`, which close `rtw89_8852c_phy_radioa_regs[]`, define RF path-B and NCTL arrays, define power/TSSI/RFE tables, and create the public `rtw89_phy_table` wrappers.

## Risks

- The file is generated-style calibration data. A single mistyped address, conditional marker, or value can silently alter PHY, RF, gain, or regulatory behavior.
- Conditional markers share the same `addr` field as hardware addresses. Moving, deleting, or misordering marker pairs can change which package/CV/RFE branch is loaded.
- The BB gain table uses packed synthetic addresses rather than hardware addresses. Edits require understanding `union rtw89_phy_bb_gain_arg`; otherwise data may be decoded into the wrong path, band, bandwidth, or gain bucket.
- `rtw89_8852c_phy_radioa_regs[]` is split by this chunk boundary. Line 8653 ends in the middle of a repeated write sequence to RF address `0x10030`; reviewing or modifying this partial sequence without the continuation can corrupt RF initialization.
- The RF loader stores extended RF entries into bounded H2C pages. Table growth outside the expected firmware page capacity can trigger warnings or failed H2C RF config.
- Because the arrays are static and exposed only through wrapper objects later in the file, compile-time breakage may be limited to syntax/type errors; semantic calibration regressions are likely to require device-level testing.

## Unresolved Cross-Chunk References

- The remainder of `rtw89_8852c_phy_radioa_regs[]` continues after line 8653 and must be read to understand the full path-A RF programming sequence.
- `rtw89_8852c_phy_radiob_regs[]`, `rtw89_8852c_phy_nctl_regs[]`, TSSI/DBW, tracking, and RFE parameter data are outside this chunk.
- Public wrappers for the arrays in this chunk are near the end of the file, outside this line range. This chunk only contains their backing arrays.
- Any comparison between RF path-A and RF path-B programming is unresolved because path-B starts later in the source.
- The meaning of individual Realtek calibration constants is hardware/firmware-specific and not documented in this chunk; only their loader semantics are visible from nearby shared code.


### chunk_2f02c3de8151_0002 lines 8654-17859

# Chunk Research: chunk_2f02c3de8151_0002

Source path: `sources/linux/drivers/net/wireless/realtek/rtw89/rtw8852c_table.c`
Line range: 8654-17859

## Scope

This chunk is a middle slice of the RTL8852C RF register tables. It starts inside `static const struct rtw89_reg2_def rtw89_8852c_phy_radioa_regs[]`, crosses the end of that RF path A table at line 16713, then continues into the beginning of `static const struct rtw89_reg2_def rtw89_8852c_phy_radiob_regs[]` through line 17859.

The chunk contains static initializer data only. There are no functions, loops, conditionals in C syntax, exported symbols, or local helper definitions in this range. The effective behavior comes from the table interpreter in `phy.c` and from the `rtw89_phy_table` wrappers later in this file.

## APIs And Data Defined

The visible data uses `struct rtw89_reg2_def`, whose fields are `u32 addr` and `u32 data`. In RF tables, ordinary rows are RF register writes, while high-nibble control rows encode conditional table flow.

Visible table coverage:

- Lines 8654-16713 continue and close `rtw89_8852c_phy_radioa_regs[]`. This section programs RF path A with many repeated writes to RF register `0x10030`, followed by register sequences for `0x000`, `0x002`, `0x005`, `0x018`, `0x01A`, `0x030`, `0x033`, `0x03E`, `0x03F`, `0x043`, `0x057`, `0x05A`, `0x05C`, `0x05D`, `0x05F`, `0x062`, `0x067`, `0x08F`, `0x096`, `0x097`, `0x0A3`, `0x0A6`, `0x0AD`, `0x0B9`, `0x0D3`, `0x0DA`, `0x0EB`, `0x0EE`, `0x0EF`, `0x0FE`, and `0x100EE` among others.
- Lines 16715-17859 start `rtw89_8852c_phy_radiob_regs[]`. The beginning of this path B table contains headline rows, then the same conditional branch/write pattern as path A. The chunk ends mid-table at a repeated register `0x030` sequence.
- The path B declaration at line 16715 is a new static table definition inside this chunk, but the exported wrapper `rtw89_8852c_phy_radiob_table` is outside the chunk near the end of the file.

The chunk includes table headline entries such as `0xF0010000`, `0xF0020000`, `0xF0320000`, and related values. These are not RF writes. `get_phy_headline()` treats top nibble `0xf` as headline metadata used to choose a configuration target by RFE/CV before the table body is interpreted.

The chunk also includes many conditional control entries:

- `0x80010000` and similar rows are `PHY_COND_BRANCH_IF`.
- `0x900...` rows are `PHY_COND_BRANCH_ELIF`.
- `0xA0000000` rows are `PHY_COND_BRANCH_ELSE`.
- `0xB0000000` rows are `PHY_COND_BRANCH_END`.
- `0x40000000` rows are `PHY_COND_CHECK`.

These rows create data-driven conditional blocks for hardware package/RFE/CV-specific RF settings. The branch rows are paired with ordinary register writes such as repeated `0x10030`, `0x033`, `0x03F`, and `0x030` programming payloads.

## Control Flow

There is no direct C control flow in this chunk. Runtime control flow is provided by `rtw89_phy_init_rf_reg()` and `rtw89_phy_init_reg()` in `phy.c`.

The expected consuming path is:

1. `rtw89_phy_init_rf_reg()` chooses the chip RF table for each RF path from `chip->rf_table[path]`, unless firmware elements override it.
2. For RTL8852C, `rtw8852c.c` assigns the chip RF table array to `&rtw89_8852c_phy_radiob_table` and `&rtw89_8852c_phy_radioa_table`. Those wrappers point to the static arrays partly covered by this chunk.
3. `rtw89_phy_init_reg()` first scans headline entries with `get_phy_headline() == PHY_HEADLINE_VALID` and selects the best target using `rtwdev->efuse.rfe_type` and `rtwdev->hal.cv` or `rtwdev->hal.acv`.
4. The interpreter walks the remaining rows. Branch/check/end rows update `is_matched` and `target_found`; ordinary rows are applied only while the selected target block is active.
5. For RTL8852C radio tables, the wrapper sets `.config = rtw89_phy_config_rf_reg_v1`, so ordinary rows are applied through `rtw89_write_rf(rtwdev, rf_path, reg->addr, RFREG_MASK, reg->data)`.

Delay pseudo-registers `0xf9` through `0xfe` are recognized by the non-v1 RF config path, but `rtw89_phy_config_rf_reg_v1()` writes all passed rows directly. The visible `0x0FE` row near the end of path A is therefore a normal RF register address in this v1 path, not the lowercase `0xfe` delay sentinel checked by the older config function.

## State And Data Effects

The chunk is immutable compile-time data. Its runtime effects occur when the RF init path iterates the tables:

- Writes affect RTL8852C RF path A for the first part of the chunk and RF path B for the latter part.
- The active branch target depends on `rtwdev->efuse.rfe_type` and chip cut/CV state. Only the matching conditional blocks reach `rtw89_write_rf()`.
- For addresses below `0x100`, `rtw89_phy_config_rf_reg_v1()` writes RF hardware but does not store the setting into the firmware RF H2C cache. For addresses at or above `0x100`, including the heavy `0x10030` and `0x100EE` sequences, it also stores packed RF config records through `rtw89_phy_cofig_rf_reg_store()`.
- The data likely configures RF gain, calibration, channel/band tables, and per-target analog front-end state. Names for the individual RF register fields are not present in this table file, so field semantics cannot be recovered from this chunk alone.

## Dependencies

- `rtw8852c_table.c` includes `phy.h`, `reg.h`, and `rtw8852c_table.h`.
- `struct rtw89_reg2_def` and `struct rtw89_phy_table` are declared in `core.h`.
- `get_phy_headline()`, `get_phy_target()`, `get_phy_cond()`, `PHY_HEADLINE_VALID`, and the `PHY_COND_*` constants are declared in `phy.h`.
- `rtw89_phy_init_reg()`, `rtw89_phy_init_rf_reg()`, `rtw89_phy_config_rf_reg_v1()`, and `rtw89_phy_cofig_rf_reg_store()` in `phy.c` implement table selection, branch interpretation, RF writes, and firmware-cache storage.
- The public table names are declared in `rtw8852c_table.h`; the static arrays in this chunk are exposed indirectly through `const struct rtw89_phy_table rtw89_8852c_phy_radioa_table` and `rtw89_8852c_phy_radiob_table` later in `rtw8852c_table.c`.
- `rtw8852c.c` wires the RTL8852C chip info to these tables through `.rf_table`.

## Risks And Invariants

- Numeric fidelity is the core invariant. A single changed `addr` or `data` literal can silently misprogram RF hardware.
- High-nibble control rows must remain balanced and ordered. A missing `0x40000000` check row, `0xA...` else row, or `0xB...` branch-end row can cause the interpreter to skip intended writes or apply the wrong RFE/CV block.
- The headline block at the start of each static RF table must match the target IDs used later by conditional rows. This chunk starts after the path A declaration and initial headlines, so path A target consistency cannot be verified locally.
- The chunk crosses a table boundary. Any automated processing must not assume a single array owns the entire line range.
- Path mapping is non-obvious in `rtw8852c.c`: the chip info lists `{&rtw89_8852c_phy_radiob_table, &rtw89_8852c_phy_radioa_table}`. The `rf_path` stored in each wrapper is the authoritative path selector used by the PHY init loop.
- The v1 RF config path treats uppercase table address `0x0FE` as a normal RF register write. Replacing or normalizing these values as if they were delay sentinels would be incorrect.
- Repeated generated-style blocks are intentionally similar across RFE/CV targets and RF paths. Deduplication or manual compaction would risk changing branch-local values that differ only by a few nibbles.

## Unresolved Cross-Chunk References

- Lines before 8654 contain the declaration and earlier entries of `rtw89_8852c_phy_radioa_regs[]`, including the path A headline entries used by `rtw89_phy_sel_headline()`.
- Lines after 17859 continue `rtw89_8852c_phy_radiob_regs[]`; the chunk ends mid conditional payload before the rest of path B table and its closing brace.
- The exported `rtw89_8852c_phy_radioa_table` and `rtw89_8852c_phy_radiob_table` wrapper definitions are outside this range near lines 57085-57097.
- The exact RF register field meanings are not defined in this source file. They depend on Realtek RTL8852C RF hardware documentation or generator inputs not visible in this repository slice.
- Firmware element override behavior in `rtwdev->fw.elm_info.rf_radio[path]` can replace these built-in tables at runtime; that override data is outside this chunk.


### chunk_c468dc12cb85_0003 lines 17860-26921

# Chunk Research: chunk_c468dc12cb85_0003

Source path: `sources/linux/drivers/net/wireless/realtek/rtw89/rtw8852c_table.c`
Line range: 17860-26921

## Scope

This chunk is a middle slice of the `static const struct rtw89_reg2_def rtw89_8852c_phy_radiob_regs[]` initializer. The array itself begins before this chunk at line 16715 and ends after this chunk before `rtw89_8852c_phy_nctl_regs[]` at line 29593. This range therefore defines no standalone C symbol, but it contributes a large set of RF register-table entries for RTL8852C radio path B.

The visible content is data-only: register/address and value pairs plus encoded PHY table flow-control directives. There are no functions, local variables, loops, conditionals in C syntax, or direct calls in the requested range. The runtime behavior comes from the shared rtw89 PHY table interpreter.

## APIs And Data

- The entries are `struct rtw89_reg2_def` tuples consumed as part of `rtw89_8852c_phy_radiob_regs[]`.
- The enclosing array is exported to the rest of the driver through `rtw89_8852c_phy_radiob_table`, which uses `.regs = rtw89_8852c_phy_radiob_regs`, `.rf_path = RF_PATH_B`, and `.config = rtw89_phy_config_rf_reg_v1`.
- The main real RF register addresses visible in this chunk are `0x030`, `0x033`, `0x03E`, `0x03F`, `0x0EF`, and extended address `0x10030`. The most frequent writes are to `0x10030` and `0x03F`.
- The range contains about 10,767 tuple literals. By encoded high-nibble class, roughly 7,201 are ordinary register tuples, 1,705 are `PHY_COND_CHECK` markers, 78 are branch-if markers, 1,627 are branch-elif markers, 78 are branch-else markers, and 78 are branch-end markers.
- The repeated directive targets include `0x80010000`, `0x90010001`, `0x90020000`, `0x90020001`, `0x90030001`, `0x90040001`, `0x90050001`, `0x90070001`, `0x90150001`, `0x90160001`, `0x90320000`, `0x90320001`, `0x90330000`, `0x90330001`, `0x90340000`, `0x90340001`, `0x90350000`, `0x90350001`, `0x90360000`, `0x90360001`, `0x903F0001`, `0x90400001`, `0xA0000000`, and `0xB0000000`.

## Control Flow

There is no native C control flow in the chunk. The apparent control flow is encoded in the high nibble of the tuple `addr` field and interpreted by `rtw89_phy_init_reg()`.

The relevant shared flow is:

1. `rtw89_phy_init_rf_reg()` selects the RF table for each path, using firmware-provided tables when present or the chip static table otherwise.
2. For path B on RTL8852C, the selected static table is `rtw89_8852c_phy_radiob_table`.
3. `rtw89_phy_init_reg()` first selects a package/headline target from table entries preceding this chunk, based on `rtwdev->efuse.rfe_type` and chip cut/version state.
4. It then walks the table and interprets encoded directives: `0x8...` branch-if, `0x9...` branch-elif, `0x4...` check, `0xA...` else, and `0xB...` end.
5. If the current branch target matches the selected headline target, ordinary tuples are applied through `rtw89_phy_config_rf_reg_v1()`.

Within this chunk, the common pattern is a branch directive such as `{0x90070001, 0}` followed by `{0x40000000, 0}` and then one or more RF writes. That means the following RF writes are conditionally active only for the matching package/RFE/CV target. Each block is closed by `{0xA0000000, 0}` else and `{0xB0000000, 0}` end directives.

## State And Side Effects

- When applied with normal I/O, ordinary entries write RF path B registers through `rtw89_write_rf()` via the `rtw89_phy_config_rf_reg_v1()` callback.
- Entries with addresses below `0x100` are direct RF register writes and are not stored into the RF H2C cache by `rtw89_phy_config_rf_reg_v1()`.
- Extended RF addresses such as `0x10030` are both written and stored into `struct rtw89_fw_h2c_rf_reg_info` for later firmware H2C programming.
- The table mutates hardware RF state, not normal C state in this source file. The visible register programming appears to configure path-B gain/index tables, RF page/index selections, and calibration or lookup-table payloads through repeated indexed writes.
- The repeated `0x033` followed by `0x03E`/`0x03F` sequences select an RF sub-index and write associated values. The long `0x10030` runs appear to stream many packed table values into an extended RF register window.

## Dependencies

- `struct rtw89_reg2_def` and `struct rtw89_phy_table` are declared in `core.h`.
- PHY branch encoding helpers and constants such as `get_phy_cond()`, `get_phy_target()`, `PHY_COND_BRANCH_IF`, `PHY_COND_CHECK`, `PHY_COND_BRANCH_ELSE`, and `PHY_COND_BRANCH_END` are declared in `phy.h`.
- Runtime parsing and application depend on `rtw89_phy_init_reg()`, `rtw89_phy_init_rf_reg()`, `rtw89_phy_config_rf_reg_v1()`, and the chip's RF read/write operations.
- Firmware table override support in `fw.c` can replace this static RF table with a firmware element for radio B, so this chunk is the static fallback/compiled-in configuration.
- Correct behavior depends on the headline entries before this chunk because those entries determine which conditional target is selected for this chunk's branch/check blocks.

## Risks

- The chunk starts in the middle of a conditional block. Any automated extraction or review that ignores preceding lines can misinterpret the first visible `0x030` writes as unconditional.
- The chunk ends in the middle of another branch block at `{0x03F, 0x00000003}`; the rest of that block continues after line 26921.
- A single malformed directive, missing check marker, or misplaced branch/end marker can silently cause the interpreter to skip intended RF writes or apply writes for the wrong RFE/CV target.
- The table is highly repetitive and opaque. Small copy/paste errors in register values such as `0x03F` payloads or `0x10030` streams are hard to detect by review and can affect RF calibration, gain, or band behavior only on specific package targets.
- Extended-address writes are cached for firmware H2C transfer. If the selected branch contains too many extended entries, the shared H2C RF page limit (`RTW89_H2C_RF_PAGE_NUM * RTW89_H2C_RF_PAGE_SIZE`) is the relevant overflow risk, though the limit is enforced outside this chunk.

## Unresolved Cross-Chunk References

- The symbol declaration and initial headline entries for `rtw89_8852c_phy_radiob_regs[]` are before line 17860.
- The branch block active at the start of this chunk begins before line 17860.
- The branch block active at the end of this chunk continues after line 26921.
- The closing brace of `rtw89_8852c_phy_radiob_regs[]`, the following `rtw89_8852c_phy_nctl_regs[]`, and the `rtw89_8852c_phy_radiob_table` wrapper are outside the requested range.
- Hardware meaning for individual RF fields such as `0x030`, `0x033`, `0x03E`, `0x03F`, and `0x10030` is not decoded in this source file; it depends on RTL8852C RF register documentation and other RF calibration code.


### chunk_ed57c4ed1706_0004 lines 26922-35034

# Chunk Research: chunk_ed57c4ed1706_0004

Source path: `sources/linux/drivers/net/wireless/realtek/rtw89/rtw8852c_table.c`
Line range: 26922-35034

## Scope

This chunk is a data-table slice of the Realtek RTW89 8852C PHY/power table source. It begins in the middle of `rtw89_8852c_phy_radiob_regs[]`, ends in the middle of `rtw89_8852c_txpwr_lmt_5g[][][][][][]`, and fully contains several smaller tables between those two oversized initializers.

No executable functions are defined in this range. The chunk defines or partially defines static/const calibration, register-programming, transmit-power, thermal-tracking, TX-shape, and regulatory limit data that later file-level structs expose to the 8852C chip descriptor and common RTW89 PHY code.

## APIs And Data Defined

Visible data objects in this chunk:

- Tail of `static const struct rtw89_reg2_def rtw89_8852c_phy_radiob_regs[]` from line 26922 through its close at line 29591. The declaration starts at line 16715, outside this chunk. These are RF path-B register/data pairs, later exported through `rtw89_8852c_phy_radiob_table`.
- Full `static const struct rtw89_reg2_def rtw89_8852c_phy_nctl_regs[]` from lines 29593-31368. This is a large NCTL/baseband register script made of `{ addr, data }` pairs, later exported through `rtw89_8852c_phy_nctl_table`.
- Full `static const struct rtw89_txpwr_byrate_cfg rtw89_8852c_txpwr_byrate[]` from lines 31370-31406. Entries encode band, NSS, rate section, starting rate index, byte count, and packed per-rate power values.
- Full thermal tracking delta swing-index arrays from lines 31408-31526: 6 GHz path A/B negative/positive arrays, 5 GHz path A/B negative/positive arrays, 2.4 GHz OFDM path A/B negative/positive arrays, and 2.4 GHz CCK path A/B negative/positive arrays.
- Full `const u8 rtw89_8852c_tx_shape_lmt[RTW89_BAND_NUM][RTW89_RS_TX_SHAPE_NUM][RTW89_REGD_NUM]` from lines 31528-31580. It maps band, rate-section TX-shape class, and regulatory domain to shaping limit selectors.
- Full `const u8 rtw89_8852c_tx_shape_lmt_ru[RTW89_BAND_NUM][RTW89_REGD_NUM]` from lines 31582-31620. It maps band and regulatory domain to RU shaping limit selectors.
- Full `const s8 rtw89_8852c_txpwr_lmt_2g[RTW89_2G_BW_NUM][RTW89_NTX_NUM][RTW89_RS_LMT_NUM][RTW89_BF_NUM][RTW89_REGD_NUM][RTW89_2G_CH_NUM]` from lines 31622-33978. This is the 2.4 GHz regulatory power-limit matrix.
- Beginning of `const s8 rtw89_8852c_txpwr_lmt_5g[RTW89_5G_BW_NUM][RTW89_NTX_NUM][RTW89_RS_LMT_NUM][RTW89_BF_NUM][RTW89_REGD_NUM][RTW89_5G_CH_NUM]` from lines 33980-35034. The initializer continues after the chunk.

The driver-facing API is indirect. Near the end of the file, outside this range, `rtw89_8852c_phy_radiob_table`, `rtw89_8852c_phy_nctl_table`, `rtw89_8852c_byr_table`, `rtw89_8852c_trk_cfg`, and `rtw89_8852c_dflt_parms` take pointers to the arrays defined here. `rtw8852c.c` then wires those exported structs into the 8852C chip info.

## Control Flow

There is no C runtime control flow in the requested lines. The control behavior is encoded by table ordering and by consumers outside this chunk:

1. RF path-B initialization iterates `rtw89_8852c_phy_radiob_regs[]` in source order through `rtw89_phy_init_rf_reg()`. For 8852C, the exported table uses `rtw89_phy_config_rf_reg_v1`, so each visible RF register pair is written to RF path B and larger encoded addresses are also stored for firmware RF-reg H2C handling.
2. NCTL initialization iterates `rtw89_8852c_phy_nctl_regs[]` in source order as the chip `nctl_table`. The visible entries include blocks in the `0x8000` range, repeated channel/path-like `0x81xx` and `0x82xx` groups, large `0x95xx`/`0x96xx`/later ranges, and a final trigger/clear sequence at `0x8080`/`0x8088`.
3. By-rate TX power loading uses `rtw89_phy_load_txpwr_byrate()`. For each `rtw89_txpwr_byrate_cfg`, that function walks `len` bytes from `data`, shifts by 8 bits per rate, and writes raw per-rate values into `rtwdev->byr[band]`.
4. Thermal tracking consumers select one of the delta swing-index arrays by band, RF path, and positive/negative thermal direction. RTW89 code expands the 30-entry arrays into larger thermal-offset tables by repeating the last entry once the delta index exceeds `DELTA_SWINGIDX_SIZE`.
5. Power-limit readers index the 2 GHz and 5 GHz matrices by bandwidth, number of TX streams, rate section, beamforming state, regulatory domain, and channel index. The common code applies regulatory selection, SAR/antenna gain handling, and optional dynamic-array overrides outside this table file.

## State And Data Effects

The chunk has no direct side effects. It does not allocate memory, take locks, branch, poll, or perform MMIO/RF writes by itself.

Indirect effects when consumed by the driver:

- `rtw89_8852c_phy_radiob_regs[]` programs RF path B state for the 8852C radio. The visible tail contains many repeated RF page/address patterns, including selector-like high address entries, writes to registers such as `0x033` and `0x03F`, and final writes around `0x0ED`, `0x100EE`, and `0x0FE`.
- `rtw89_8852c_phy_nctl_regs[]` programs NCTL/baseband state and appears to load a large hardware micro-sequence or table into PHY/NCTL address space. Because ordering is preserved by the loader, repeated writes to the same address, such as `0x8080`, are meaningful.
- `rtw89_8852c_txpwr_byrate[]` initializes the device's per-rate base transmit-power offsets for 2 GHz, 5 GHz, and 6 GHz bands. Packed constants such as `0x50505050`, `0x34383c40`, and `0x00000000` become byte-sized power entries.
- Thermal delta arrays affect runtime TX power tracking as temperature changes. Positive and negative arrays are separate, and path A/path B values are not always identical.
- TX shape tables restrict or select spectral shaping behavior by regulatory domain. FCC/IC/Mexico commonly get nonzero shaping selectors in 2 GHz and 5 GHz rows; most 6 GHz rows visible here are zero.
- The 2 GHz and partial 5 GHz power-limit matrices provide signed 8-bit regulatory limits. Many entries are normal small positive values, while `127` appears as a sentinel-like maximum/no-limit value used throughout regulatory tables.

## Dependencies

Visible includes at the top of the file, outside this chunk, are `phy.h`, `reg.h`, and `rtw8852c_table.h`.

Important type and constant dependencies:

- `struct rtw89_reg2_def` is defined in `core.h` as two `u32` fields, `addr` and `data`.
- `struct rtw89_phy_table`, `struct rtw89_txpwr_table`, TX power rule structs, and `struct rtw89_rfe_parms` are defined in `core.h` and provide the pointer contracts used by the exported wrappers.
- `struct rtw89_txpwr_byrate_cfg` and `struct rtw89_txpwr_track_cfg` are defined in `phy.h`.
- Dimension macros and enums include `DELTA_SWINGIDX_SIZE`, `RTW89_BAND_NUM`, `RTW89_RS_TX_SHAPE_NUM`, `RTW89_REGD_NUM`, `RTW89_2G_BW_NUM`, `RTW89_5G_BW_NUM`, `RTW89_NTX_NUM`, `RTW89_RS_LMT_NUM`, `RTW89_BF_NUM`, `RTW89_2G_CH_NUM`, and `RTW89_5G_CH_NUM`.
- Regulatory-domain designators visible in designated initializers include `RTW89_WW`, `RTW89_FCC`, `RTW89_ETSI`, `RTW89_MKK`, `RTW89_IC`, `RTW89_KCC`, `RTW89_ACMA`, `RTW89_CN`, `RTW89_UK`, `RTW89_MEXICO`, `RTW89_UKRAINE`, `RTW89_CHILE`, `RTW89_QATAR`, and `RTW89_THAILAND`.
- `rtw89_phy_config_rf_reg_v1`, `rtw89_phy_load_txpwr_byrate`, `rtw89_phy_read_txpwr_limit`, and RFK/thermal tracking code in `rtw8852c_rfk.c` are the main consumers that give these data tables runtime meaning.
- The final exported wrappers and chip-info references are outside the chunk: `rtw89_8852c_phy_radiob_table`, `rtw89_8852c_phy_nctl_table`, `rtw89_8852c_trk_cfg`, `rtw89_8852c_dflt_parms`, and the 8852C chip descriptor in `rtw8852c.c`.

## Risks And Invariants

- Boundary risk: line 26922 starts mid-entry group inside `rtw89_8852c_phy_radiob_regs[]`. The table declaration, earlier RF path-B programming sequence, and immediately preceding entries are outside the chunk.
- Boundary risk: line 35034 stops in the middle of one 5 GHz regulatory-domain/channel group: `[0][0][2][0][RTW89_CN][15] = 127` is visible, but the remaining domains for channel index 15 and the rest of the 5 GHz matrix follow in later lines.
- RF and NCTL register arrays are order-sensitive. Reordering, removing apparent duplicates, or normalizing repeated writes could change hardware programming.
- `struct rtw89_reg2_def` uses raw address/data pairs with no local validation. Wrong addresses or values can silently program incorrect RF/PHY state.
- The by-rate table stores four byte-sized signed-looking values inside a `u32`. Endianness in the source constant is consumed by repeated `data & 0xff` then `data >>= 8`, so the least-significant byte maps to the first rate index.
- Thermal tracking arrays must have exactly `DELTA_SWINGIDX_SIZE` entries for each row. Consumer code indexes up to this size and repeats the last value for larger thermal deltas.
- Multi-dimensional regulatory arrays rely on enum and macro ordering. A change to `RTW89_REGD_NUM`, regulatory enum values, rate-section indexes, bandwidth indexes, or channel-index mapping without regenerating these tables would corrupt lookups.
- `127` appears frequently in TX power limit tables and likely has special "not constrained" semantics in the surrounding regulatory logic. Treating it as a literal low-level dBm value would be unsafe.
- Sparse designated initializers leave unspecified entries as zero. In signed power-limit tables, zero may be a real cap or a default; consumers must distinguish by context rather than assuming omitted entries are invalid.
- These tables encode regulatory behavior. Incorrect values can cause either underpowered operation or regulatory noncompliance.

## Unresolved Cross-Chunk References

- The start and majority of `rtw89_8852c_phy_radiob_regs[]` are before this chunk at line 16715 through line 26921.
- The exported `rtw89_8852c_phy_radiob_table` wrapper is after this chunk near line 57092 and supplies RF path B plus the `rtw89_phy_config_rf_reg_v1` callback.
- The exported `rtw89_8852c_phy_nctl_table` wrapper is after this chunk near line 57099.
- The `rtw89_8852c_byr_table`, `rtw89_8852c_trk_cfg`, and `rtw89_8852c_dflt_parms` structs that expose by-rate, thermal tracking, TX power limit, and TX shape data are after this chunk near lines 57105-57159.
- The rest of `rtw89_8852c_txpwr_lmt_5g` continues after line 35034 and closes later at line 36952.
- 6 GHz TX power limit tables, RU power limit tables, TSSI tables, and final RFE parameter assembly are outside this line range.
- The actual RF/NCTL register semantics require Realtek hardware documentation or generated table provenance; this source slice only exposes raw addresses and values.


### chunk_8b1f50945f8b_0005 lines 35035-41895

# Chunk Research: chunk_8b1f50945f8b_0005

Source: `sources/linux/drivers/net/wireless/realtek/rtw89/rtw8852c_table.c`
Line range: 35035-41895

## Scope

This chunk covers a contiguous slice of Realtek rtw89 RTL8852C transmit-power limit data. It starts in the middle of `rtw89_8852c_txpwr_lmt_5g` and then enters the beginning and middle of `rtw89_8852c_txpwr_lmt_6g`.

The chunk contains no functions, branches, loops, macros, or executable statements. Its behavior comes from C static initialization of large `const s8` multidimensional tables that are later read by PHY transmit-power limit code.

## APIs And Data

### `rtw89_8852c_txpwr_lmt_5g`

The first part of the chunk continues this declaration, which begins before the requested range:

```c
static
const s8 rtw89_8852c_txpwr_lmt_5g[RTW89_5G_BW_NUM][RTW89_NTX_NUM]
                                 [RTW89_RS_LMT_NUM][RTW89_BF_NUM]
                                 [RTW89_REGD_NUM][RTW89_5G_CH_NUM]
```

Visible lines populate 5 GHz power limits for selected combinations of:

- bandwidth index: `0` through `3` in this chunk
- transmit chain count index: `0` and `1`
- rate-section limit index: only `2` is visible here, corresponding to `RTW89_RS_MCS`
- beamforming index: `0` and `1`, though not all combinations are present
- regulatory domain: `RTW89_FCC`, `RTW89_ETSI`, `RTW89_MKK`, `RTW89_IC`, `RTW89_KCC`, `RTW89_ACMA`, `RTW89_CN`, `RTW89_UK`, `RTW89_MEXICO`, `RTW89_UKRAINE`, `RTW89_CHILE`, `RTW89_QATAR`, and `RTW89_THAILAND`
- 5 GHz channel-table indexes, including indexes `0` through `52` with sparse omissions depending on the bandwidth/rate/beamforming tuple

The chunk begins at `[0][0][2][0][RTW89_UK][15]`, so earlier 5 GHz entries for the same table and even the same tuple are outside this chunk. The 5 GHz table closes at line 36952.

Values are signed 8-bit RF power-limit entries. In this visible section, common values include positive limits such as `54`, `62`, `66`, `70`, and `72`, plus many `127` sentinel-like entries used throughout the table. No semantic constant is named for `127` in the initializer itself, so consumers must interpret it by convention or through surrounding PHY logic.

### `rtw89_8852c_txpwr_lmt_6g`

At line 36955 this chunk starts the declaration of the 6 GHz limit table:

```c
static
const s8 rtw89_8852c_txpwr_lmt_6g[RTW89_6G_BW_NUM][RTW89_NTX_NUM]
                                 [RTW89_RS_LMT_NUM][RTW89_BF_NUM]
                                 [RTW89_REGD_NUM][NUM_OF_RTW89_REG_6GHZ_POWER]
                                 [RTW89_6G_CH_NUM]
```

Visible lines initialize 6 GHz limits for:

- bandwidth index: `0` through `3` appear in this chunk, but the table continues after the line range
- transmit chain count index: `0` and `1`
- rate-section limit indexes: `1` (`RTW89_RS_OFDM`) and `2` (`RTW89_RS_MCS`) are visible
- beamforming index: `0` and `1`, depending on tuple
- regulatory domains: `RTW89_WW`, `RTW89_FCC`, `RTW89_ETSI`, `RTW89_MKK`, `RTW89_IC`, `RTW89_KCC`, `RTW89_ACMA`, `RTW89_CHILE`, `RTW89_QATAR`, `RTW89_UK`, and `RTW89_THAILAND`
- 6 GHz regulatory power type index: `0` and `1` are visible, corresponding to VLP and LPI; index `2` (STD) is not visible in this chunk
- 6 GHz channel-table indexes `0` through `119` in visible portions, matching `RTW89_6G_CH_NUM`

The 6 GHz table does not end in this chunk. The requested range stops at `[0][1][2][0][RTW89_THAILAND][0][75]`, and the same tuple continues immediately after line 41895.

## Control Flow

There is no local control flow in this chunk. The data path is:

1. `rtw89_8852c_dflt_parms` later stores pointers to `rtw89_8852c_txpwr_lmt_5g` and `rtw89_8852c_txpwr_lmt_6g` in its `.rule_5ghz.lmt` and `.rule_6ghz.lmt` members.
2. PHY code reads these pointers through `rtwdev->rfe_parms`.
3. `rtw89_phy_read_txpwr_limit()` chooses the band-specific table, maps the runtime channel to a channel-table index, indexes by bandwidth, NTX, rate section, BF flag, regulatory domain, and for 6 GHz the 6 GHz power type.
4. If a selected entry is zero, the reader falls back to the `RTW89_WW` default entry. This means omitted static initializers, which default to zero, are intentionally meaningful.
5. The selected RF limit is converted to MAC format and combined with antenna-gain, SAR, and TPE constraints before being returned.

Firmware-provided RFE data can replace the default table pointers at runtime through firmware tx-power limit loading. This chunk is therefore the built-in default data, not necessarily the only data source used by a running device.

## State And Dependencies

The chunk contributes read-only global state:

- `rtw89_8852c_txpwr_lmt_5g`: static file-local `const s8` 5 GHz limit table
- `rtw89_8852c_txpwr_lmt_6g`: static file-local `const s8` 6 GHz limit table

The array shapes depend on constants and enums from rtw89 core headers:

- `RTW89_5G_BW_NUM`, `RTW89_6G_BW_NUM`
- `RTW89_NTX_NUM`
- `RTW89_RS_LMT_NUM`
- `RTW89_BF_NUM`
- `RTW89_REGD_NUM`
- `RTW89_5G_CH_NUM`, `RTW89_6G_CH_NUM`
- `NUM_OF_RTW89_REG_6GHZ_POWER`
- regulatory enum values such as `RTW89_WW`, `RTW89_FCC`, `RTW89_ETSI`, `RTW89_MKK`, `RTW89_IC`, `RTW89_KCC`, `RTW89_ACMA`, `RTW89_CN`, `RTW89_UK`, `RTW89_MEXICO`, `RTW89_UKRAINE`, `RTW89_CHILE`, `RTW89_QATAR`, and `RTW89_THAILAND`

Runtime interpretation depends on:

- `rtw89_channel_to_idx()` and `rtw89_channel_6g_to_idx()` for translating hardware channels to the table's final dimension
- `rtw89_regd_get()` and firmware regulatory state for selecting `regd`
- `rtwdev->regulatory.reg_6ghz_power` for selecting the 6 GHz power-type dimension
- `rtw89_phy_read_txpwr_limit()` for fallback and final limit calculation
- SAR, antenna-gain, TPE, and RF-to-MAC conversion helpers that further constrain or transform the raw table value

## Risks

- The chunk begins and ends inside active table initializers. Reviewing only this chunk cannot prove table completeness for any enclosing tuple.
- Sparse designated initializers intentionally leave many entries as zero. Because the consumer treats zero as "fallback to WW", accidental omission of a non-WW entry changes behavior without compile-time failure.
- `127` appears frequently and likely acts as a special permissive or invalid/unlimited marker by convention, but this chunk does not define that meaning. Misinterpreting `127` as an ordinary dBm-derived limit would be unsafe.
- The indexes are numeric for bandwidth, NTX, rate section, BF, 6 GHz power type, and channel index. Any enum reordering or channel-index mapping change would silently retarget many values.
- Regulatory-domain coverage differs between the 5 GHz and 6 GHz visible sections. For example, the 6 GHz portion uses `RTW89_WW` extensively and omits some 5 GHz domains in visible lines, while the 5 GHz portion includes `RTW89_CN`, `RTW89_MEXICO`, and `RTW89_UKRAINE`.
- The built-in defaults can be overridden by firmware-loaded RFE table data, so static-table research alone may not explain observed runtime power limits on all devices.
- Since values are regulatory transmit-power data, incorrect edits can create compliance or connectivity regressions.

## Unresolved Cross-Chunk References

- The beginning of `rtw89_8852c_txpwr_lmt_5g` is before line 35035 and is needed to understand earlier bandwidth/rate/regulatory entries and the exact context for the first visible `[0][0][2][0]` tuple.
- The end of `rtw89_8852c_txpwr_lmt_6g` is after line 41895 and is needed to know the remaining 6 GHz entries and where the table closes.
- The declaration and contents of `rtw89_8852c_txpwr_lmt_2g` are outside this chunk, but all three band tables are grouped together in `rtw89_8852c_dflt_parms`.
- RU power-limit tables (`rtw89_8852c_txpwr_lmt_ru_*`) are outside this chunk and are used by related OFDMA/RU lookup paths.
- `rtw89_8852c_dflt_parms` is much later in the file and provides the visible API surface by connecting these static arrays to the chip's RFE parameters.
- The exact semantic meaning of power values, units, and sentinel `127` must be confirmed in shared PHY/FW code or vendor table-generation rules outside this chunk.


### chunk_8fc57ab292f5_0006 lines 41896-49282

# Chunk Research: chunk_8fc57ab292f5_0006

Source path: `sources/linux/drivers/net/wireless/realtek/rtw89/rtw8852c_table.c`
Line range: 41896-49282

## Scope

This chunk is data-only content from the Realtek `rtw89` RTL8852C table source. It contains no functions, loops, branches, or direct hardware I/O. The visible data belongs to transmit-power regulatory limit tables used by the PHY power-limit path:

- The tail of `rtw89_8852c_txpwr_lmt_6g`, a 6 GHz non-RU transmit-power limit table declared at lines 36954-36958 and closed in this chunk at line 46231.
- The complete `rtw89_8852c_txpwr_lmt_ru_2g` table, declared at lines 46233-46235 and closed at line 47412.
- The beginning and middle of `rtw89_8852c_txpwr_lmt_ru_5g`, declared at lines 47414-47416 and continuing beyond the requested end line.

The entries are sparse C designated initializers indexed by bandwidth or RU size, number of TX chains, rate section and beamforming state for the non-RU table, regulatory domain, 6 GHz power class where applicable, and channel index.

## APIs And Data Defined

- `rtw89_8852c_txpwr_lmt_6g` has type `const s8 [RTW89_6G_BW_NUM][RTW89_NTX_NUM][RTW89_RS_LMT_NUM][RTW89_BF_NUM][RTW89_REGD_NUM][NUM_OF_RTW89_REG_6GHZ_POWER][RTW89_6G_CH_NUM]`. This chunk starts inside that initializer at `[0][1][2][0][RTW89_FCC][1][77] = -2` and includes the final `};`.
- `rtw89_8852c_txpwr_lmt_ru_2g` has type `const s8 [RTW89_RU_NUM][RTW89_NTX_NUM][RTW89_REGD_NUM][RTW89_2G_CH_NUM]`. The chunk includes its full declaration and initializer.
- `rtw89_8852c_txpwr_lmt_ru_5g` has type `const s8 [RTW89_RU_NUM][RTW89_NTX_NUM][RTW89_REGD_NUM][RTW89_5G_CH_NUM]`. The chunk includes entries through `[2][0][RTW89_UK][35]` at line 49282; the rest of that regulatory/channel group and later entries are outside this range.
- The public wiring is indirect: `rtw89_8852c_dflt_parms` assigns these arrays to `.rule_6ghz.lmt`, `.rule_2ghz.lmt_ru`, and `.rule_5ghz.lmt_ru` later in the same file.
- Index constants come from `core.h`: `RTW89_NTX_NUM` is two TX-chain modes, `RTW89_BF_NUM` is non-BF/BF, `RTW89_RS_LMT_NUM` covers CCK/OFDM/MCS limit sections, `RTW89_RU_NUM` covers RU26/RU52/RU106/RU52_26/RU106_26, `RTW89_2G_CH_NUM` is 14, and `RTW89_5G_CH_NUM` is 53.

## Control Flow

There is no chunk-local runtime control flow. The consuming flow is:

1. RTL8852C chip setup selects `rtw89_8852c_dflt_parms`.
2. Channel changes call the PHY transmit-power limit setup path.
3. `rtw89_phy_read_txpwr_limit()` indexes `.rule_6ghz.lmt` for 6 GHz non-RU limits by band, bandwidth, TX count, rate section, BF state, regulatory domain, 6 GHz power class, and channel index.
4. `rtw89_phy_read_txpwr_limit_ru()` indexes `.rule_2ghz.lmt_ru` or `.rule_5ghz.lmt_ru` by band, RU size, TX count, regulatory domain, and channel index.
5. If a domain-specific table cell is zero, the read helpers fall back to the `RTW89_WW` entry. The resulting limit is converted from RF units to MAC units and then constrained by antenna gain, SAR, and transmit power envelope rules.

The numeric table values therefore affect control flow indirectly by changing the limits selected for subsequent firmware/HW transmit-power programming.

## State And Data Effects

- The arrays are `static const`; this chunk does not mutate driver state.
- Consumers treat values as signed 8-bit RF-domain power limits. Visible values include negative offsets such as `-20`, `-6`, `-4`, and `-2`, ordinary positive limits such as `12`, `34`, `52`, `70`, and `82`, and many `127` placeholders.
- Unspecified designated-initializer cells are zero. In the read helpers, zero has semantic weight because it triggers fallback to `RTW89_WW`, so missing entries are not equivalent to explicit low limits.
- For 6 GHz non-RU limits, this chunk covers regulatory-domain and 6 GHz power-class distinctions for the tail of the table. It includes domains such as `RTW89_FCC`, `RTW89_ETSI`, `RTW89_MKK`, `RTW89_IC`, `RTW89_KCC`, `RTW89_ACMA`, `RTW89_CHILE`, `RTW89_QATAR`, `RTW89_UK`, and `RTW89_THAILAND`, with some entries also using `RTW89_CN`, `RTW89_MEXICO`, and `RTW89_UKRAINE` in the RU tables.
- For 2 GHz RU limits, this chunk fully defines RU-specific per-regulatory per-channel behavior for channels indexed 0-13. Channel index 13 is commonly set to `127`, while lower channels have domain-specific values.
- For 5 GHz RU limits, the chunk starts at world-wide entries and continues through part of RU index 2, NTX index 0, channel index 35. It does not contain a closing brace for the 5 GHz RU table.

## Dependencies

- `rtw8852c_table.c` includes `phy.h`, `reg.h`, and `rtw8852c_table.h`.
- `rtw8852c_table.h` exposes `rtw89_8852c_dflt_parms`; the individual arrays in this chunk are file-local `static const` data.
- `core.h` defines the table dimensions and enum indexes: channel counts, regulatory-domain IDs, 6 GHz power classes, bandwidth counts, RU size IDs, TX count IDs, rate-section IDs, and BF IDs.
- `phy.c` contains the main consumers: `rtw89_phy_read_txpwr_limit()`, `rtw89_phy_read_txpwr_limit_ru()`, and the fill/set helpers that package limits into firmware command structures.
- Regulatory-domain selection comes from `rtw89_regd_get()` and firmware/country regulatory state. 6 GHz power class selection uses `rtwdev->regulatory.reg_6ghz_power`.
- Additional constraints from SAR, antenna gain, and transmit-power-envelope logic are applied after these table lookups.

## Risks And Invariants

- Table index ordering is the key invariant. Swapping dimensions, regulatory enum names, NTX indexes, BF indexes, or RU indexes would compile but program incorrect power limits.
- The chunk begins and ends inside large initializers. Local validation cannot prove the full 6 GHz table shape before line 41896 or the full 5 GHz RU table shape after line 49282.
- `0` means fallback in the read helpers; it is not simply a harmless default. Adding or removing an explicit nonzero initializer can change regulatory behavior.
- `127` appears frequently as a sentinel-like high/no-limit value in these tables. Because the read path converts and then takes minima with SAR/TPE/antenna-derived limits, changing `127` to a normal value can become an active cap.
- The arrays are regulatory data. Incorrect values may cause over-limit transmission, underpowered operation, country-specific channel failures, or failed compliance testing.
- The 6 GHz table has an extra power-class dimension, while 2 GHz and 5 GHz RU tables do not. Any code generation or manual editing must preserve that difference.
- The requested end line cuts the 5 GHz RU table after `[2][0][RTW89_UK][35]`, leaving the rest of the same channel's domain entries outside this report; cross-chunk merging must not interpret that as an intentionally incomplete channel group.

## Unresolved Cross-Chunk References

- Lines before 41896 contain the declaration and earlier initializer entries of `rtw89_8852c_txpwr_lmt_6g`; they are needed to understand the full 6 GHz non-RU table.
- Lines after 49282 contain the remainder and closing brace of `rtw89_8852c_txpwr_lmt_ru_5g`, plus the later `rtw89_8852c_txpwr_lmt_ru_6g` table.
- The later `rtw89_8852c_dflt_parms` initializer wires these local arrays into the exported RTL8852C RFE parameters; that wiring is outside the requested line range.
- Exact channel-index-to-channel-number mapping comes from `rtw89_channel_to_idx()` and channel lists in `core.h`; this chunk only shows numeric channel indexes.
- The authoritative source for these regulatory values is not visible in the chunk, so the reason for individual country/channel differences and sentinel values must be verified against Realtek regulatory data or generated-table inputs.


### chunk_dbe343edc819_0007 lines 49283-57142

# Chunk Research: chunk_dbe343edc819_0007

Source: `sources/linux/drivers/net/wireless/realtek/rtw89/rtw8852c_table.c`
Line range: 49283-57142

## Scope

This chunk begins inside the `rtw89_8852c_txpwr_lmt_ru_5g` initializer, covers the complete `rtw89_8852c_txpwr_lmt_ru_6g` initializer, and then reaches the exported table wrapper objects at the end of the file. The last visible line is only the first field of `rtw89_8852c_dflt_parms`; the rest of that structure is outside this chunk.

## APIs and exported objects

- Completes the static 5 GHz OFDMA/RU transmit-power limit array `rtw89_8852c_txpwr_lmt_ru_5g`, whose declaration starts at line 47415 outside this chunk.
- Defines the static 6 GHz OFDMA/RU transmit-power limit array:
  `rtw89_8852c_txpwr_lmt_ru_6g[RTW89_RU_NUM][RTW89_NTX_NUM][RTW89_REGD_NUM][NUM_OF_RTW89_REG_6GHZ_POWER][RTW89_6G_CH_NUM]`.
- Exports PHY table descriptors declared in `rtw8852c_table.h`:
  `rtw89_8852c_phy_bb_table`, `rtw89_8852c_phy_bb_gain_table`, `rtw89_8852c_phy_radioa_table`, `rtw89_8852c_phy_radiob_table`, and `rtw89_8852c_phy_nctl_table`.
- Defines the static by-rate power wrapper `rtw89_8852c_byr_table`, which points at `rtw89_8852c_txpwr_byrate`, records its `ARRAY_SIZE`, and uses `rtw89_phy_load_txpwr_byrate` as the loader callback.
- Exports `rtw89_8852c_trk_cfg`, a `struct rtw89_txpwr_track_cfg` binding all 2 GHz, 5 GHz, 6 GHz, path A/B, CCK, positive-temperature, and negative-temperature delta swing-index tables.
- Exports `rtw89_8852c_tssi_dbw_table`, a `struct rtw89_phy_tssi_dbw_table` with four band-edge rows: `RTW89_TSSI_BANDEDGE_FLAT`, `LOW`, `MID`, and `HIGH`.
- Starts exported `rtw89_8852c_dflt_parms` and shows `.byr_tbl = &rtw89_8852c_byr_table`; the band-rule and TX-shape fields are initialized after this chunk.

## Data and state

The visible 5 GHz RU limit tail uses sparse designated initializers over RU index, transmit-chain count, regulatory domain, and 5 GHz channel index. The values are `s8` regulatory power caps. `127` appears throughout as a sentinel-like unrestricted/invalid/not-applicable cap used by the surrounding rtw89 power-limit machinery; negative values appear in the 6 GHz table.

The 6 GHz RU table is the dominant state in this chunk. It is indexed by RU size, NTX, regulatory domain, 6 GHz power type, and 6 GHz channel index. Early entries for `RTW89_WW` populate both 6 GHz power-type indices `0` and `1`; later entries cover named regulatory domains such as `RTW89_FCC`, `RTW89_ETSI`, `RTW89_MKK`, `RTW89_IC`, `RTW89_KCC`, `RTW89_ACMA`, `RTW89_CHILE`, `RTW89_QATAR`, `RTW89_UK`, and `RTW89_THAILAND`. Many unsupported combinations are explicitly set to `127`, while allowed combinations use small negative limits such as `-40`, `-18`, `-16`, `-14`, `-12`, `-10`, or `0`.

The exported `struct rtw89_phy_table` wrappers are metadata, not register data themselves. They point to static register arrays from earlier file regions, set `n_regs` with `ARRAY_SIZE`, and set `rf_path` to either don't-care `0`, `RF_PATH_A`, or `RF_PATH_B`. The radio A/B tables also set `.config = rtw89_phy_config_rf_reg_v1`; BB, BB gain, and NCTL leave `.config` zero so callers use their default configuration path.

`rtw89_8852c_trk_cfg` is pure pointer state. It does not compute temperature compensation; it maps the generic tracking contract in `struct rtw89_txpwr_track_cfg` to chip-specific static arrays declared near lines 31408-31523.

`rtw89_8852c_tssi_dbw_table` stores fixed `u32` per-band-edge values for TSSI bandwidth/band-edge compensation. `FLAT` is all zero. `LOW`, `MID`, and `HIGH` use progressively larger hex values across 15 sub-bandwidth slots.

## Control flow

There is no executable control flow in the table initializers. Runtime behavior is indirect:

- PHY init code consumes each `struct rtw89_phy_table`, iterates `table->regs` up to `table->n_regs`, uses headline/condition selection, and applies each register through either the table-specific `.config` callback or a caller-provided default.
- RF register tables for paths A and B route through `rtw89_phy_config_rf_reg_v1`; the RF path value in the wrapper determines which radio path is configured.
- By-rate TX power loading calls `rtw89_phy_load_txpwr_byrate` through `rtw89_8852c_byr_table.load`, which iterates the by-rate config table and writes decoded byte fields into `rtwdev->byr`.
- The RU limit arrays are read by the power-limit selection path via `rtw89_rfe_parms` band rules. This chunk only shows the start of the default RFE parameter object, so the visible connection is the by-rate table pointer; the actual `.rule_6ghz.lmt_ru` link to `rtw89_8852c_txpwr_lmt_ru_6g` appears after the requested range.

## Dependencies

- Type and dimension definitions come from rtw89 core/PHY headers: `struct rtw89_phy_table`, `struct rtw89_txpwr_table`, `struct rtw89_rfe_parms`, `struct rtw89_txpwr_track_cfg`, `struct rtw89_phy_tssi_dbw_table`, `RTW89_RU_NUM`, `RTW89_NTX_NUM`, `RTW89_REGD_NUM`, `RTW89_5G_CH_NUM`, `RTW89_6G_CH_NUM`, and `NUM_OF_RTW89_REG_6GHZ_POWER`.
- Regulatory-domain enum constants used as designated indices include `RTW89_WW`, `RTW89_FCC`, `RTW89_ETSI`, `RTW89_MKK`, `RTW89_IC`, `RTW89_KCC`, `RTW89_ACMA`, `RTW89_CN`, `RTW89_UK`, `RTW89_MEXICO`, `RTW89_UKRAINE`, `RTW89_CHILE`, `RTW89_QATAR`, and `RTW89_THAILAND`.
- PHY table wrappers depend on static arrays defined before this chunk: `rtw89_8852c_phy_bb_regs`, `rtw89_8852c_phy_bb_reg_gain`, `rtw89_8852c_phy_radioa_regs`, `rtw89_8852c_phy_radiob_regs`, and `rtw89_8852c_phy_nctl_regs`.
- The tracking config depends on `_txpwr_track_delta_swingidx_*` arrays from the earlier thermal tracking section.
- The default RFE parameters depend on power tables declared in earlier chunks and, after this range, bind them into the public `rtw89_8852c_dflt_parms` object.

## Risks

- The chunk starts mid-array. Reviewers cannot validate the full `rtw89_8852c_txpwr_lmt_ru_5g` dimensions, opening values, or declaration from this range alone.
- Sparse designated initializers leave unspecified cells zero-initialized. For `s8` regulatory limits, an unintended missing entry can silently become `0`, which is very different from the common `127` sentinel-like value or the negative 6 GHz caps.
- The table shape relies on enum ordinals and macro dimensions matching the generated data. Any enum reorder or dimension change can compile while changing semantic lookup results if designated indices remain in range.
- The 6 GHz table has an extra power-type dimension. Swapping or misinterpreting the `[0]` and `[1]` 6 GHz power-class indices would apply wrong RU limits without local control-flow evidence.
- Regulatory values are dense and repetitive; copy-generation mistakes are hard to detect by inspection. The tables also mix positive 5 GHz caps, negative 6 GHz caps, and `127` entries, so validation should be domain-aware.
- `rtw89_8852c_dflt_parms` is only partially visible. Any report limited to this chunk cannot prove that the 2/5/6 GHz rules and TX-shape pointers are correctly wired.

## Unresolved cross-chunk references

- Declaration and earlier body of `rtw89_8852c_txpwr_lmt_ru_5g` start before line 49283 and must be checked in the previous chunk.
- `rtw89_8852c_dflt_parms` continues after line 57142; the rule pointers to `rtw89_8852c_txpwr_lmt_2g`, `rtw89_8852c_txpwr_lmt_ru_2g`, `rtw89_8852c_txpwr_lmt_5g`, `rtw89_8852c_txpwr_lmt_ru_5g`, `rtw89_8852c_txpwr_lmt_6g`, `rtw89_8852c_txpwr_lmt_ru_6g`, `rtw89_8852c_tx_shape_lmt`, and `rtw89_8852c_tx_shape_lmt_ru` are outside this chunk.
- The actual register data arrays referenced by the exported PHY table wrappers are all earlier in the file and not visible here.
- Runtime consumers in `phy.c`, `fw.c`, and chip setup code determine how these objects are selected and applied; this chunk only defines the data objects and pointers.


### chunk_3dca3b94b899_0008 lines 57143-57159

# Chunk Research: chunk_3dca3b94b899_0008

Source path: `sources/linux/drivers/net/wireless/realtek/rtw89/rtw8852c_table.c`
Line range: 57143-57159

## Scope

This chunk is the closing portion of the exported `const struct rtw89_rfe_parms rtw89_8852c_dflt_parms` initializer. It binds RTW8852C default RFE transmit-power limit tables for 2.4 GHz, 5 GHz, and 6 GHz operation, plus TX-shape limit tables, into the common `rtw89_rfe_parms` structure.

## APIs And Data Exposed

- Initializes `.rule_2ghz.lmt` with `&rtw89_8852c_txpwr_lmt_2g` and `.rule_2ghz.lmt_ru` with `&rtw89_8852c_txpwr_lmt_ru_2g`.
- Initializes `.rule_5ghz.lmt` with `&rtw89_8852c_txpwr_lmt_5g` and `.rule_5ghz.lmt_ru` with `&rtw89_8852c_txpwr_lmt_ru_5g`.
- Initializes `.rule_6ghz.lmt` with `&rtw89_8852c_txpwr_lmt_6g` and `.rule_6ghz.lmt_ru` with `&rtw89_8852c_txpwr_lmt_ru_6g`.
- Initializes `.tx_shape.lmt` with `&rtw89_8852c_tx_shape_lmt` and `.tx_shape.lmt_ru` with `&rtw89_8852c_tx_shape_lmt_ru`.
- Completes the definition of `rtw89_8852c_dflt_parms`, which is declared in `rtw8852c_table.h` and selected by the RTW8852C chip-info table through `.dflt_parms = &rtw89_8852c_dflt_parms`.

The assigned pointer types are defined by `struct rtw89_txpwr_rule_2ghz`, `struct rtw89_txpwr_rule_5ghz`, `struct rtw89_txpwr_rule_6ghz`, and `struct rtw89_tx_shape` in `core.h`. Those types encode the multidimensional table dimensions expected by the common PHY/regulatory code.

## Control Flow

There is no executable control flow inside this chunk. Runtime behavior is indirect:

- During RTW8852C device setup, the chip-info entry points `rtwdev->rfe_parms` at this default parameter object unless firmware/RFE-specific configuration replaces fields elsewhere.
- `rtw89_phy_read_txpwr_limit()` dereferences the `.rule_*ghz.lmt` pointers according to band, bandwidth, transmit chain count, rate section, beamforming state, regulatory domain, 6 GHz power mode, and channel index.
- `rtw89_phy_read_txpwr_limit_ru()` dereferences the `.rule_*ghz.lmt_ru` pointers for OFDMA RU power limits.
- `rtw8852c_set_tx_shape()` reads `rfe_parms->tx_shape.lmt` by band, rate-section shape selector, and regulatory domain to choose TX shaping/band-edge configuration.

## State And Invariants

- The chunk contributes immutable global state: `rtw89_8852c_dflt_parms` is `const`, and all referenced tables are static calibration/regulatory data for this chipset.
- Each non-NULL pointer is required for normal default RTW8852C operation. The common PHY readers do not perform NULL checks before dereferencing these fields.
- The table symbol dimensions must exactly match the pointer types in `core.h`; otherwise this file would fail compilation or, if dimensions were mismatched through an incorrect declaration, consumers would index the wrong memory layout.
- The default object does not initialize `rule_da_*` or `has_da` in this chunk, so direct-antenna-gain override data is absent unless another configuration path supplies it.

## Dependencies

- Earlier in this same source file, the referenced tables are defined:
  - `rtw89_8852c_tx_shape_lmt`
  - `rtw89_8852c_tx_shape_lmt_ru`
  - `rtw89_8852c_txpwr_lmt_2g`
  - `rtw89_8852c_txpwr_lmt_5g`
  - `rtw89_8852c_txpwr_lmt_6g`
  - `rtw89_8852c_txpwr_lmt_ru_2g`
  - `rtw89_8852c_txpwr_lmt_ru_5g`
  - `rtw89_8852c_txpwr_lmt_ru_6g`
- `core.h` provides the `rtw89_rfe_parms` layout and nested pointer types.
- `phy.c` contains the generic transmit-power limit and RU-limit consumers.
- `rtw8852c.c` consumes the default parameter object through RTW8852C chip-info initialization and uses the TX-shape pointer in chip-specific baseband setup.

## Risks

- Any swapped 2 GHz/5 GHz/6 GHz pointer or RU/non-RU pointer would compile only if types line up, but would produce incorrect regulatory power limits at runtime.
- Missing or zero-filled entries in the referenced limit tables are resolved by fallback logic in the PHY readers for some regulatory domains, but that fallback is outside this chunk and depends on the table contents.
- Because consumers dereference through `rtwdev->rfe_parms` without local NULL checks for these fields, partial initialization of this object would be a hard runtime fault.
- The TX-shape RU pointer is initialized here, but visible RTW8852C TX-shape code in nearby consumers reads only `.tx_shape.lmt`; use of `.lmt_ru` may be firmware-driven or handled outside the inspected slice.

## Unresolved Cross-Chunk References

- The full beginning of `rtw89_8852c_dflt_parms` is outside this line range; this chunk only shows the power-limit/TX-shape tail and final closing brace.
- Correctness of the referenced table contents and regulatory fallback values depends on earlier chunks covering the large static table definitions.
- Firmware-loaded RFE parameter override paths in `fw.c` can replace the default pointers in a runtime `rtw89_rfe_parms` instance; that behavior is outside this chunk.

